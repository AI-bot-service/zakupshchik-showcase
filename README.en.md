# Zakupshchik (Procurement Scout)

[Русский](README.md) · **English**

**An AI robot for a software sales team: it finds quick procurement deals on Russian B2B platforms, matches them against the product catalog and drafts a commercial offer for the manager.**

![Status](https://img.shields.io/badge/status-hackathon%20prototype-6f42c1)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Chrome MV3](https://img.shields.io/badge/extension-Chrome%20MV3-4285F4?logo=googlechrome&logoColor=white)
![Tests](https://img.shields.io/badge/tests-140-2ea44f)

![Zakupshchik: deal list](assets/deals.png)

Built during a 48-hour sprint at the
«IIkuznitsa» AI agents hackathon 2026 (Softline), task «Software marketplace robot». The interface is in Russian.

> This is the project showcase: the problem, screenshots, key decisions and numbers. The code is not
> published here; commercial use requires an agreement with the authors.

---

## The problem

Managers at a software distributor spend the whole day scrolling through hundreds of tenders on
dozens of B2B platforms. A profitable single-supplier purchase under 1M RUB lives for 2–3 days and
is often gone before anyone finds it. About 94 % of tenders are irrelevant anyway: services,
hardware, competitive auctions, SME-only purchases.

The required chain: find a deal → match it with the catalog → pick the suitable ones → build an
offer → notify the manager and explain why the deal is worth it. The robot never submits anything to
a platform; a person does.

![How it works](assets/how-it-works.png)

## What it does

```
platforms ─► collect every 5 min ─► rule filter ─► analysis agent ─► "N of 6" ─► offer DOCX/PDF
                                    no LLM, 0 RUB   spec, catalog,     code, not      company
                                    drops ~94 %     quotes             the model      template
                                                                                         │
                                                                                         ▼
          manager: "Deals" portal · Chrome extension with notifications · e-mail + daily Excel
```

- **Collection** from the Moscow Supplier Portal (public JSON API, cards and attachments), TEK-Torg
  and Fabrikant. A new platform of the same kind is one line of config.
- **Rule filter without an LLM** drops services, hardware, budgets above 1M RUB, auctions,
  SME-only purchases and expired deadlines, and states the reason in plain words.
- **Analysis agent** reads the card and the specification from attachments (docx, pdf, doc),
  searches the store.softline.ru catalog (15.9k items) and finds restrictions (domestic software
  registry, "no equivalents", FSTEC license) with a verbatim quote from the document.
- **"N of 6" score**: software is in the catalog, budget under 1M, simple procedure, payment terms,
  time to apply, catalog prices fit the budget.
- **Offer** in DOCX and PDF on the company template: SKUs and prices from the catalog; a missing
  price is highlighted and left out of the total.
- **For the manager**: a portal with deal stamps and logs, a Chrome extension (hot deal notification
  and analysis in a side panel next to the tender), an e-mail per deal and a daily Excel report.

## Screenshots

### Deal card

Deal progress, six conditions with a reason for each, "why", catalog items with a quote from the
tender, documents and the ready offer.

<img src="assets/deal-card.png" width="820" alt="Deal card">

### On a phone

<table>
  <tr>
    <td align="center" width="50%"><img src="assets/mobile-deals.png" width="300" alt="Deals on a phone"></td>
    <td align="center" width="50%"><img src="assets/mobile-card.png" width="300" alt="Deal card on a phone"></td>
  </tr>
  <tr>
    <td align="center"><b>Deals</b><br>tabs, sorting, stamp filter</td>
    <td align="center"><b>Card</b><br>"Worth taking" stamp, 6 of 6 conditions</td>
  </tr>
</table>

## Key decisions

**Code decides, the model only reads documents.** The agent returns facts: what is being bought,
which catalog item fits, what restrictions the spec has. The "N of 6" score and the priority are
computed by deterministic code, and the breakdown is shown to the manager. Code checks that every
quote really exists in the tender text and every catalog item came from a search result, not from
the model's imagination.

**Cheap before expensive.** Rules without an LLM drop about 94 % of tenders at zero cost. The agent
spends tokens only on what passed the filter.

**Rules change without a developer.** Search words, stop words, thresholds and weights live in the
database under the "Admin" tab: every edit creates a version with history and rollback, and the deal
log shows which version scored it.

**Agent tools are read-only.** Submitting to a platform, prices and discounts, signing the offer are
done by a person. "Take it", "Offer sent" and "Skip" with a reason go into the deal log, and skip
reasons are later used to tune the rules.

**Quality checked on labeled data.** 92 tenders collected by the robot from three platforms were
labeled by hand. Stop words and the prompt were fixed based on the errors, then the run was repeated.

## Architecture

```mermaid
flowchart LR
    P1["Supplier Portal<br/>JSON API"] --> C
    P2["TEK-Torg, Fabrikant<br/>public lists"] --> C
    subgraph W["worker (APScheduler)"]
        C["collect<br/>every 5 min"] --> F["rule filter<br/>no LLM"]
        F --> A["analysis agent<br/>tool calling"]
        A --> S["'N of 6' score<br/>code"]
        S --> K["offer DOCX → PDF<br/>LibreOffice"]
    end
    A -- "catalog search<br/>pg_trgm" --> DB[("PostgreSQL 16")]
    A -- "OpenAI-compatible gateway" --> LLM["GLM-5.3 → fallback Kimi K2.6"]
    S --> DB
    K --> DB
    T["Traefik"] --> APP["app<br/>FastAPI + Jinja"]
    APP --> DB
    EXT["Chrome MV3 extension"] -- "device key" --> T
    W -- "e-mail + Excel" --> M["Yandex Cloud Postbox"]
```

- Portal, robot and migrations are three containers of one image in Docker Compose. Non-root,
  read-only filesystem, exposed only through Traefik.
- The application DB role is not the owner; Alembic migrations run under a separate role.
- Models go through an OpenAI-compatible gateway with a fallback chain: if a provider fails, the
  request goes to the next one.
- Every model and tool call is logged with tokens, cost and duration.

## Numbers

| Metric | Value |
|---|---|
| Rule filter: relevant tenders that passed | 100 % (9 of 9) |
| Rule filter: irrelevant ones correctly dropped | 96 % (78 of 81) |
| Agent: catalog item matches the label | 100 % (11 of 11) |
| Tenders recommended by the robot that are really relevant | 100 % (6 of 6) |
| Cost of analysing one tender | 3.72 RUB |
| LLM cost per month for three platforms | ≈ 650–820 RUB |
| From a new tender to the manager's e-mail | ≈ 1.5 min |

Cost is the provider's actual charge from the production log, not an estimate from the price list.
The labeled set is small (9 relevant tenders) and there is no hold-out set; that is an honest
limitation of the evaluation.

## Not done

- Closed platforms (B2B-Center, Berezka, RTS-market and others) are in the registry, but crawling
  them from the manager's browser via the extension is not implemented.
- No CRM or 1C integration: e-mail was enough for the task.
- Submitting to a platform and signing the offer is done by a person, by design.

## Stack

| Layer | Technologies |
|---|---|
| Backend | Python 3.13, FastAPI, Pydantic 2, SQLAlchemy 2 + Alembic, APScheduler, uv |
| Agent | tool calling via an OpenAI-compatible gateway, GLM-5.3 with Kimi K2.6 fallback, Gemini Flash for explanations, prompts in files |
| Catalog search | PostgreSQL 16, pg_trgm |
| Documents | python-docx, pypdf, openpyxl, LibreOffice Writer (PDF) |
| UI | Jinja templates, CSS tokens, no frontend build, CSP without inline scripts, mobile layout |
| Extension | Chrome Manifest V3: notifications, side panel, per-device keys |
| E-mail | Yandex Cloud Postbox (HTTPS API) |
| Infrastructure | Docker Compose, Traefik, non-root, read-only FS, trivy with no HIGH/CRITICAL |
| Quality | ruff, mypy --strict, pytest (140 tests), 92 labeled tenders to evaluate the agent |

## Author

Aleksei Russkikh: [@Rubitco1](https://t.me/Rubitco1), team «Neirokod». Problem framing, architecture,
agent, backend, UI, extension, infrastructure. Built with Claude Code.
