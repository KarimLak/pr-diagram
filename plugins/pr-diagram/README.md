# PR Diagram

A skill that adds a Mermaid diagram of **what a pull request changes** to the PR description. It reads the diff, picks the diagram that fits the change (sequence, flowchart, state, ER/class or component graph), names the real endpoints, classes, tables and flags, highlights what is new, and writes it between markers so later runs replace it instead of piling up. GitHub and GitLab draw Mermaid natively, right in the description, so reviewers see the shape of the change before they read a line of it.

## When it runs

- When your agent opens a pull request: the diagram goes into the description the PR is created with.
- When you ask: "add a diagram to PR 123", "diagram what this branch does", "refresh the diagram on my PR".
- After new commits change the shape of an open PR, the diagram is redrawn in place.

## Examples

The skill picks the diagram from the shape of the change. Each one lands in the PR description under a `## Diagram` heading, with a one-line caption; green marks what the PR adds, yellow what it changes. These are the diagrams as GitHub draws them.

### Sequence diagram: a new request path

*PR: "Let users upload a profile photo".* The new flow is shaded; loading the profile is there for context.

![Sequence diagram of a new profile photo upload flow, with the new steps shaded green](images/sequence.png)

### Flowchart: logic behind a feature flag

*PR: "Semantic search behind the `semantic-search` flag".* Both branches are drawn, so reviewers see the flag-off path is untouched.

![Flowchart of a search request split by the semantic-search flag, new path in green](images/flowchart.png)

### State diagram: a new step in a lifecycle

*PR: "Let customers request refunds".* Two new states join the order lifecycle.

![State diagram of an order lifecycle with the new RefundRequested and Refunded states in green](images/state.png)

### ER diagram: new tables and relations

*PR: "Comments and likes on posts".* `COMMENTS` and `COMMENT_LIKES` are new; the tables they point to are drawn without their columns.

![ER diagram of the new COMMENTS and COMMENT_LIKES tables and their relations](images/er.png)

### Class diagram: a new abstraction

*PR: "Put payments behind a `PaymentGateway` interface".* Checkout stops calling Stripe directly, and tests get a fake.

![Class diagram of a new PaymentGateway interface with Stripe and fake implementations](images/class.png)

### Component graph: a refactor, before and after

*PR: "Move notifications out of web-api into a worker".*

![Component graph of notifications moving from web-api into a queue and a worker, before and after](images/component.png)

## What it does, and doesn't

- One diagram per PR, two at most, about 15 nodes, so it stays readable at PR width.
- Draws what the code does, checked against the diff and its tests, not what the ticket says.
- Skips PRs with no shape to draw (dependency bumps, typos, one-line config), and says so.
- Replaces only its own marked section; the rest of the description, including your PR template, is kept.
- Asks before editing a PR someone else opened.
- Uses colors that stay readable in light and dark themes.

## Why Mermaid

Mermaid is the one diagram format GitHub and GitLab draw straight from text in a PR description. So the diagram is plain text: nothing to render, upload or host, it follows light and dark mode, and a later run updates it by replacing text between two markers. Tools like D2, PlantUML or Graphviz lay out big diagrams better, but each would need an image rendered and hosted for every PR.

## Requirements

Git and the GitHub CLI, logged in. On GitLab, the GitLab CLI.

## Privacy

The skill talks only to your own repository host, with your own login, to read the pull request and write the diagram into its description. It has no server, no scripts and no telemetry, and its author receives nothing. See PRIVACY.md.

## License

MIT, see LICENSE.
