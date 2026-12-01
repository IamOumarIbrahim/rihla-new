# Rihla Phase 3 - Mermaid diagrams

How to use: copy everything between the inner ```mermaid and ``` lines
(or the whole block) and paste it into mermaid.live, GitHub, Notion or
any Markdown editor that supports Mermaid.

---

## Figure 1.1 Rihla architecture and where each test level enters

````markdown
```mermaid
%%{init: {"flowchart": {"nodeSpacing": 60, "rankSpacing": 70}}}%%
flowchart TD
    subgraph electron["Electron app"]
        UI["Screens<br/>React + Ant Design"]
        JS["api.js<br/>one call per endpoint"]
    end

    subgraph server["Python server"]
        API["Flask REST API<br/>server.py, 65 routes"]
        RULES["Business rules<br/>database_core, database_events"]
        DB["db.py<br/>SQLite SQL to Postgres"]
    end

    PG[("PostgreSQL<br/>13 tables")]

    UI -->|fetch| JS
    JS -->|HTTP JSON| API
    API -->|calls| RULES
    RULES -->|queries| DB
    DB -->|SQL| PG

    SYS["System tests<br/>23 manual, capture.js"]
    INT["Integration tests<br/>8 tests, unittest"]
    UNIT["Unit tests<br/>80 tests, unittest"]

    SYS -.->|clicks| UI
    INT -.->|test_client| API
    UNIT -.->|direct call| RULES
```
````

---

## Figure 2.1 Test cases per component

Totals only (Mermaid cannot stack bars). The unit / integration / system
split is in Table 2.2.

````markdown
```mermaid
%%{init: {"xyChart": {"width": 900, "height": 450}}}%%
xychart-beta
    title "Test cases per component (total 111)"
    x-axis ["Accounts", "Cancellations", "Events", "Booking", "Venue Ops", "Reviews", "Pricing", "Admin", "Fleet"]
    y-axis "Test cases" 0 --> 25
    bar [24, 15, 14, 13, 12, 9, 9, 8, 7]
```
````

Short names used so the labels do not overlap:
Accounts = Accounts and Sign-in, Cancellations = Cancellations and Refunds,
Events = Events and Venues, Booking = Booking and Shopping List,
Venue Ops = Venue Operations, Reviews = Reviews and Support Tickets,
Pricing = Pricing, Payment and Receipts, Admin = Administration and Reports,
Fleet = Fleet and Dispatch.

---

## Figure 2.2 Statement and branch coverage of the server

Bars are statements, the line is branches.

````markdown
```mermaid
%%{init: {"xyChart": {"width": 900, "height": 450}}}%%
xychart-beta
    title "Coverage per file (bar = statements, line = branches)"
    x-axis ["server.py", "db.py", "database_events.py", "database_core.py", "config.py"]
    y-axis "Coverage %" 0 --> 100
    bar [49, 97, 76, 89, 100]
    line [26, 92, 66, 83, 100]
```
````

---

## Figure 3.1 Refund by time left, with the tested boundaries

````markdown
```mermaid
%%{init: {"xyChart": {"width": 900, "height": 400}}}%%
xychart-beta
    title "Refund by time left before the event starts"
    x-axis ["72h", "60h", "48h", "47:59", "36h", "24h", "23:59", "12h", "Start"]
    y-axis "Refund %" 0 --> 100
    line [100, 100, 100, 50, 50, 50, 0, 0, 0]
```
````

---

## Figure 3.2 Control flow graph of refund_percent_for

````markdown
```mermaid
%%{init: {"flowchart": {"nodeSpacing": 70, "rankSpacing": 60}}}%%
flowchart TD
    n1{"1 now is None?"}
    n2["2 now = datetime.now()"]
    n3["3 hours_left = (start - now) / 3600"]
    n4{"4 hours_left >= 48?"}
    n5(["5 return 100"])
    n6{"6 hours_left >= 24?"}
    n7(["7 return 50"])
    n8(["8 return None (too late)"])

    n1 -->|yes, path 1| n2
    n1 -->|no| n3
    n2 --> n3
    n3 --> n4
    n4 -->|yes, path 2| n5
    n4 -->|no| n6
    n6 -->|yes, path 3| n7
    n6 -->|no, path 4| n8
```
````

---

Figures 3.3 to 3.7 are screenshots and terminal logs, so they are not
in this file.
