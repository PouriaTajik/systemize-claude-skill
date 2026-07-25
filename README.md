![Business Process Architect](assets/banner.svg)

# Business Process Architect

An interactive AI tool that designs the **right** business process structure for *your* specific business — and only then works out what's safe to automate.

It's built on one hard truth: **automation amplifies whatever process you already have.** Automate a good process and it runs faster. Automate a broken one and it fails faster, at scale — the same mistakes now reach every customer, automatically. So this tool fixes and designs first, and triages for automation second.

## Why it's different

Most "AI business helpers" ask two or three questions and hand you a generic template. A generic process is worthless — the entire value is *fit*. So this tool runs a **deep, multi-round discovery interview**, one theme at a time, digging wherever your answers reveal a leak or a missing number, before it designs anything. The depth is the point.

It's also **business-model-aware.** As soon as it learns what kind of business you run, it goes deeper using a model-specific playbook:

- **SaaS / subscription** — retention, churn, activation, expansion
- **E-commerce** — contribution margin per order, repeat rate, returns
- **Marketplace** — liquidity, take rate, off-platform leakage
- **Services / agency / trades** — utilization, pricing, scope creep, capacity

## How it works

![How it works: deep interview, model-aware, tailored blueprint](assets/flow.svg)

**See a full session:** [`EXAMPLE.md`](EXAMPLE.md) walks through a real run on a DTC skincare brand — including the moment it catches a "70% margin" that's actually break-even.

## What you get

A tailored **Process Blueprint**:

1. Your business snapshot, mirrored back
2. Your core process map (acquire → convert → deliver → retain → run/finance)
3. A ranked leak report, each leak tied to the number it's costing
4. A **Fix-first list** — broken processes to redesign *before* automating
5. An **Automate-next list** — only stable processes, with a realistic how and payoff
6. The one metric each redesigned process should move
7. A 30 / 60 / 90 day sequence, ordered so nothing broken ever gets automated

## Two ways to use it

**1. Install it as a Claude skill (full experience)**
Download `business-process-architect.skill` from the [releases](../../releases) (or package it yourself, see below) and add it to Claude. Then just say something like *"help me fix my business processes"* and it takes over.

**2. Zero-install (paste and go)**
Open [`process-architect-paste-prompt.md`](process-architect-paste-prompt.md), copy the prompt inside, and paste it into a new chat with Claude. No setup required.

## Repo structure

```
business-process-architect/
├── SKILL.md                          # the skill
├── README.md
├── LICENSE                           # MIT
├── CONTRIBUTING.md                   # how to contribute
├── RELEASING.md                      # how to publish a .skill release
├── EXAMPLE.md                        # a full worked session
├── process-architect-paste-prompt.md # the no-install version
├── assets/                           # banner + diagram (and your screenshots)
└── references/
    ├── discovery-interview.md        # the deep question bank
    ├── blueprint-output.md           # the output template
    └── models/
        ├── saas.md
        ├── ecommerce.md
        ├── marketplace.md
        └── services.md
```

## Packaging it into a `.skill` file

If you edit the skill and want to repackage it, use Anthropic's skill packager (from the skill-creator tools) or zip the folder so `SKILL.md` sits at the archive root, and rename the archive to `business-process-architect.skill`.

## Screenshots

The diagram above shows the flow, and [`EXAMPLE.md`](EXAMPLE.md) shows a full transcript. Want to see it live in Claude? Drop your own screenshots of a session into `assets/` and reference them here — e.g. `![Interview in progress](assets/screenshot-interview.png)`.

## Releases

The installable `.skill` file is published on the [Releases](../../releases) page, not committed to the source tree. Maintainers: see [RELEASING.md](RELEASING.md) for how to cut a release and attach the `.skill`.

## Contributing

Improvements to the model deep-dives, the interview, or a whole new business model are all welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, adapt it for your own business or clients.

---

Built by **Pouria** — I talk about business and AI. If this was useful, a ⭐ on the repo helps, and you can follow along for more.
