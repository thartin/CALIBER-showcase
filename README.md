# Wildfire Cost Causation

**Wildfire risk, investment planning and cost-causation evidence for electric utilities, in modules that work alone or together.**

By **Adam Hatefi** · [Owrang Solutions](https://owrang.io/solutions/) · In development

> This is a showcase repository. It describes the product; the source code is private and is not included here. *Wildfire Cost Causation* is a working name.

---

## What it is

Wildfire costs have become a major part of what electric utilities ask their customers to pay: mitigation, insurance, and the consequences of fires. Utilities have to decide where and when to spend to reduce the risk, and every rate case has to decide how the costs are shared among customers. Without evidence about where the risk actually sits on the system, what each measure would do about it, and whose service depends on each facility, those decisions fall back on broad averages.

Wildfire Cost Causation is software that utilities run on their own machines. It estimates wildfire risk on each of a utility's transmission and distribution facilities from historical evidence. It shows where, when and how to invest to reduce that risk, and what the plan does to rates. It then turns the result into revenue-allocation and rate-design evidence for a rate case, with every result reproducible and every policy choice stated openly.

## The modules

| | |
|---|---|
| **Risk** | Wildfire risk for each pole, segment of line and circuit-mile, by cause, estimated from the utility's own history and public records, with its uncertainty. It also prepares a report for the utility's own insurance renewal, which states the risk and never a price. |
| **Rate Case** | Two halves that work together. **Revenue Requirements** shows where, when and how to invest to reduce wildfire risk: a library of mitigation measures, the portfolio that does the most within the budget and the limits on crews, permits and supplies, a multi-year schedule, and the plan's cost carried through to each class's rates. **Rate Design** connects costs to the customers whose service depends on each facility, allocates the authorized revenue requirement so that it reconciles exactly, and evaluates rate-design options and their bill impacts. |
| **Operations** *(later)* | Each segment's fire risk now and over the coming days, from the same calibrated model fed live conditions. How familiar today's conditions are to the model is shown as confidence. Risk levels are calibrated to actual fires, never to past shutoff decisions. It advises; the utility sets the levels at which it acts. |

Each module runs on its own and can take its inputs from another module, from the utility's own systems or from another vendor's model. A utility can adopt one module at a time, or use them together in place of a set of separate tools.

### An interactive planner

Planners build and edit an investment plan on a map and a timeline. They can lock projects, change limits, and watch wildfire risk, shutoff hours, cost and each class's rate impact update as they go, with plans compared side by side. Those instant figures are always labeled as estimates, with their error. Only a full, verified run of a settled plan can go into a filing.

### What-if testing

A planner can test a change to the utility's lines and equipment in the model and see the risk reduction it would bring: moving a line underground, covering a conductor, stronger poles, wider vegetation clearance, different protection settings. Each result can be traced back step by step, so the planner can see why the model gives its answer. Every effect is color-coded by the strength of the evidence behind it, and the utility decides how to use it. Machine learning gives instant answers, suggests where an upgrade would work best and what to try, and warns when a question is outside the model's experience, but it never sets a result by itself. Testing a physical change on our model uses the Risk module.

### A model that keeps improving

The Risk model is developed with a proprietary model-development mechanism that continuously and recursively improves its results to maximize accuracy. The mechanism is part of how we build and update the model; it is not part of the software a utility runs. An improvement is adopted only after it is tested on years and places it was not found in. It then reaches utilities in a tested, versioned model update, and a run already filed stays on the version it was filed with.

## Who it's for

- **Utility rate and risk analysts** preparing rate cases.
- **Wildfire mitigation and investment planners** deciding where and when to spend.
- **Commission staff** reviewing a utility's proposal.
- **Intervenors and their consultants**, who need to test a utility's numbers.
- **Consultants** preparing cost-of-service studies.

## What it produces

- Wildfire risk for each pole, each segment of line and each circuit-mile, by cause.
- What-if results for proposed changes to lines and equipment, each with its evidence level.
- Investment plans: which measures, where and in which years, how much risk each removes for its cost, and what the plan does to each class's rates.
- Each customer class's share of responsibility for wildfire costs, with its uncertainty.
- An allocation of the authorized wildfire revenue requirement that reconciles to it exactly.
- Rate-design options and their bill impacts.
- A report for the utility's own insurance renewal.
- Exhibits and a reproducible record of every run, ready for testimony.

## How it fits together

```mermaid
flowchart LR
  U["The utility's own data<br/>facilities, network,<br/>customers, history"] --> R
  P["Public records<br/>fire, weather,<br/>landscape"] --> R
  R["Risk<br/>risk by facility"] --> RR["Rate Case:<br/>Revenue Requirements<br/>where, when and how to invest"]
  RR --> RD["Rate Case:<br/>Rate Design<br/>cost responsibility,<br/>allocation, rate design"]
  RD --> T["Testimony and<br/>commission review"]
  X["Other models and the<br/>utility's own systems"] -.-> RR
  X -.-> RD
  R -.-> OP["Operations (later)<br/>live risk"]
```

## What it is not

- **Not a finding of fault.** Every output states that customer cost responsibility is a cost-of-service allocation under an adopted methodology, never legal responsibility for an ignition.
- **Not a recovery decision.** It takes the authorized revenue requirement as given and allocates it. Modeled harm to society informs the allocation and never becomes a recoverable amount.
- **Not yet an operational tool.** Live risk and support for shutoff decisions are the later Operations module, and even then it advises while the utility decides.
- **Not a predetermined outcome.** It doesn't presume which customer class gains or loses.
- **Not a billing system.** It produces tariff options and bill impacts for analysis, not bills.

## Principles it's built on

- **On the utility's own machines, under the utility's own settings.** How the software uses the network, whether any data leaves the machine, and whether it uses live data are the utility's choices. The defaults are the most protective. The software reaches only its maker's own service, for updates, license activation and crash reports the user chooses to send. Nothing else leaves the machine, and every model run works with the network cut off. It collects no usage statistics, and nothing ever connects into a utility's machine. Inside the utility's own workspace the model uses its data at full precision; what goes outside, and in what form, is the utility's decision. The software warns about and labels sensitive data rather than refusing, and every change of a setting is recorded in the utility's own log.
- **Complete on one utility's data.** Every module works fully on a single utility's own data. Learning across utilities, when it comes, will be optional and off by default.
- **Reproducible.** Every run writes a record of its inputs, settings and random seeds that lets any licensed party regenerate the same results exactly.
- **Policy choices are explicit.** Ratemaking choices belong to the parties and the commission. Each one is recorded with the run and reported apart from the modeled result.
- **Uncertainty is shown, not hidden.** Results come with their uncertainty, separating the randomness of fire itself from uncertainty in the model.
- **Reviewable.** Commission staff and the parties to a proceeding can get review licenses and inspect the source code under a confidentiality agreement.
- **Tested in the open.** It is built to be validated against published science and public historical fire records, with every test reported, pass or fail.
- **Secure by design.** It is built to SOC 2's security requirements.

## Built with

| | |
|---|---|
| Program | A desktop program for Windows and Linux with a guided flow, a command line for batch runs and automation, and an interface other software can call |
| Languages | Python, with Rust for the simulation's speed |
| Data | Public and synthetic data only during the build; a utility's own data stays under its own settings |

## How it's kept trustworthy

It is built with Claude Code under a written specification and process: planned milestones, an independent checkpoint at the end of each one, and automated guards that are each proven to catch the defect they guard against. Five test suites run from the start, covering:

- **Offline:** every test runs with networking cut off.
- **Reproducibility:** each run is repeated from its record and every output compared.
- **Guards:** each automated guard is shown to catch the defect it watches for.
- **Privacy:** every file the program writes is searched for planted test customers, who may appear only inside the encrypted customer files.
- **Performance:** run time and memory are held to set budgets.

## Where it stands (December 2026)

**In development.** The build began in December 2026. Built so far: data import and quality checks, a demo utility made from public data, and tracing which customers depend on each line. Under way now: cost allocation, reconciliation and rate design. Next come the risk model and what-if testing, then the desktop application and a full demo study. The Risk and Rate Case modules come first and Operations last. Nothing is ready for use on a real utility's data yet.

---

### About this repository

This repository contains no source code. The product and its code are proprietary and confidential.
Copyright © 2026 Adam Hatefi. All rights reserved.
Questions or early access: [owrang.io/contact](https://owrang.io/contact/)
