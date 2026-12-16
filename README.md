# pr-diagram

An agent skill that adds a Mermaid diagram of **what a pull request changes** to the PR description. It reads the diff, picks the diagram that fits the change (sequence, flowchart, state, ER/class or component graph), names the real endpoints, classes, tables and flags, highlights what is new, and writes it between markers so later runs replace it instead of piling up. GitHub and GitLab draw Mermaid natively, right in the description, so reviewers see the shape of the change before they read a line of it.

Works with Claude Code (as a plugin or a plain skill) and with any agent that reads `SKILL.md` skills.

Listed in the [Claude plugin directory](https://claude.ai/customize/plugins/id/9f1ab15f-fe47-41f2-bed4-c24b0c421103%40anthropic-plugin-directory) for Claude Code, Cowork and the Claude apps.

## Examples

The skill picks the diagram from the shape of the change. Each one lands in the PR description under a `## Diagram` heading, with a one-line caption; green marks what the PR adds, yellow what it changes.

### Sequence diagram: a new request path

*PR: "Let users upload a profile photo".* The new flow is shaded; loading the profile is there for context.

```mermaid
sequenceDiagram
    actor U as User
    participant W as web app
    participant A as media-api
    participant S as object storage
    participant Q as thumbnail queue
    U->>W: Open profile
    W->>A: GET /profile
    rect rgba(46,160,67,0.15)
    U->>W: Picks a photo
    W->>A: POST /uploads
    A-->>W: upload id and target, valid 10 min
    W->>S: PUT photo
    W->>A: POST /uploads/id/complete
    A->>Q: enqueue MakeThumbnails
    alt thumbnails ready
        A-->>W: 200 with image sizes
    else still processing
        A-->>W: 202, poll again
    end
    end
```

### Flowchart: logic behind a feature flag

*PR: "Semantic search behind the `semantic-search` flag".* Both branches are drawn, so reviewers see the flag-off path is untouched.

```mermaid
flowchart TD
    req["GET /search?q=term"] --> flag{"semantic-search flag"}
    flag -->|"flag off"| kw["KeywordSearch.run()"]
    flag -->|"flag on"| emb["EmbeddingSearch.run()"]
    emb --> idx[("vector index")]
    emb -->|"no results"| kw
    kw --> page["SearchResultsPage"]
    emb --> page
    classDef added fill:#dafbe1,stroke:#1a7f37,color:#000
    class flag,emb,idx added
```

### State diagram: a new step in a lifecycle

*PR: "Let customers request refunds".* Two new states join the order lifecycle.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Paid: payment captured
    Pending --> Cancelled: customer cancels
    Paid --> Shipped: label printed
    Shipped --> Delivered: carrier confirms
    Paid --> RefundRequested: customer asks
    Delivered --> RefundRequested: within 30 days
    RefundRequested --> Refunded: approved
    RefundRequested --> Paid: rejected
    Refunded --> [*]
    Delivered --> [*]
    Cancelled --> [*]
    classDef added fill:#dafbe1,stroke:#1a7f37,color:#000
    class RefundRequested, Refunded added
```

### ER diagram: new tables and relations

*PR: "Comments and likes on posts".* `COMMENTS` and `COMMENT_LIKES` are new; the tables they point to are drawn without their columns.

```mermaid
erDiagram
    USERS ||--o{ POSTS : "writes"
    POSTS ||--o{ COMMENTS : "has"
    USERS ||--o{ COMMENTS : "writes"
    COMMENTS ||--o{ COMMENT_LIKES : "receives"
    USERS ||--o{ COMMENT_LIKES : "gives"
    COMMENTS {
        bigint id PK
        bigint post_id FK
        bigint author_id FK
        text body
        datetime created_at
    }
    COMMENT_LIKES {
        bigint comment_id PK, FK
        bigint user_id PK, FK
        datetime created_at
    }
```

### Class diagram: a new abstraction

*PR: "Put payments behind a `PaymentGateway` interface".* Checkout stops calling Stripe directly, and tests get a fake.

```mermaid
classDiagram
    class CheckoutService {
        +placeOrder(cart) Order
    }
    class PaymentGateway {
        <<interface>>
        +charge(amount, card) Payment
        +refund(paymentId) Refund
    }
    class StripeGateway {
        +charge(amount, card) Payment
        +refund(paymentId) Refund
    }
    class FakeGateway {
        +charge(amount, card) Payment
        +refund(paymentId) Refund
    }
    CheckoutService --> PaymentGateway : uses
    PaymentGateway <|.. StripeGateway
    PaymentGateway <|.. FakeGateway
    style PaymentGateway fill:#dafbe1,stroke:#1a7f37,color:#000
    style FakeGateway fill:#dafbe1,stroke:#1a7f37,color:#000
    style CheckoutService fill:#fff8c5,stroke:#9a6700,color:#000
    style StripeGateway fill:#fff8c5,stroke:#9a6700,color:#000
```

### Component graph: a refactor, before and after

*PR: "Move notifications out of web-api into a worker".*

```mermaid
flowchart TB
    subgraph before["Before"]
        direction LR
        api1["web-api"] -->|"sends inline"| smtp1["SMTP"]
    end
    subgraph after["After"]
        direction LR
        api2["web-api"] -->|"publishes NotificationRequested"| q[("notifications queue")]
        q --> worker["notification-worker"]
        worker --> smtp2["SMTP"]
        worker --> push["push service"]
    end
    before ~~~ after
    classDef added fill:#dafbe1,stroke:#1a7f37,color:#000
    classDef changed fill:#fff8c5,stroke:#9a6700,color:#000
    class q,worker,push added
    class api2 changed
```

## Why Mermaid

Mermaid is the one diagram format GitHub and GitLab draw straight from text in a PR description. So the diagram is plain text: nothing to render, upload or host, it follows light and dark mode, and a later run updates it by replacing text between two markers. Tools like D2, PlantUML or Graphviz lay out big diagrams better, but each would need an image rendered and hosted for every PR.

## Install

### Claude Code plugin (updates when the repo changes)

```
/plugin marketplace add KarimLak/pr-diagram
/plugin install pr-diagram@pr-diagram
```

To get new versions: `/plugin marketplace update pr-diagram`, or turn on auto-update for the marketplace in `/plugin`.

### skills CLI (Claude Code, Cursor, Codex and other agents)

```
npx skills add KarimLak/pr-diagram
```

### By hand

Copy `plugins/pr-diagram/skills/pr-diagram/` into `~/.claude/skills/` (every project) or `.claude/skills/` (one repo).

## Use

- **Automatically:** the skill triggers when the agent opens a PR (`gh pr create`, "open a draft PR", a ship command), and the diagram goes into the body the PR is created with.
- **On demand:** "add a diagram to PR 123", "diagram what this branch does", "refresh the diagram on my PR".

Agents can skip a skill when they are busy. To make the diagram happen on **every** PR, add this line to your `~/.claude/CLAUDE.md` (or `AGENTS.md`):

```markdown
- Every time you open a pull request, use the `pr-diagram` skill first so the PR description includes a diagram of the change.
```

## What it does, and doesn't

- One diagram per PR, two at most, about 15 nodes, so it stays readable at PR width.
- Draws what the code does, checked against the diff and its tests, not what the ticket says.
- Skips PRs with no shape to draw (dependency bumps, typos, one-line config), and says so.
- Plain Markdown and JSON: no scripts or binaries run on your machine.
- Replaces only its own `<!-- pr-diagram:start -->` … `<!-- pr-diagram:end -->` section; the rest of the description, including your PR template, is kept.
- Asks before editing a PR someone else opened.
- Uses colors that stay readable in light and dark themes, and follows syntax rules that avoid the usual rendering errors.

## Requirements

`git` and the GitHub CLI (`gh`, logged in). On GitLab, `glab`.

## Develop

```
claude plugin validate . --strict                                     # marketplace
claude plugin validate plugins/pr-diagram --strict --profile directory   # plugin, skill and directory checks
```

Release: bump `version` in `plugins/pr-diagram/.claude-plugin/plugin.json`, then `claude plugin tag plugins/pr-diagram` and push the tag.

The plugin itself lives in `plugins/pr-diagram/` (what users install and what the Claude directory reviews); this README, CI and the marketplace stay outside it.

## Privacy

**Services it talks to:** only your own repository host, GitHub (through `gh`) or GitLab (through `glab`), with your own login, to read the pull request and write the diagram into its description. Nothing else.

The plugin has no server, no scripts and no telemetry, and its author receives nothing. See [PRIVACY.md](plugins/pr-diagram/PRIVACY.md).

## License

[MIT](LICENSE)
