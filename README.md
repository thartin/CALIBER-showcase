# Wildfire Cost Causation

**Wildfire Cost Causation provides electric utilities with wildfire risk, investment planning and cost-causation evidence, in modules that work alone or together.**

By **Adam Hatefi** · [Owrang Solutions](https://owrang.io/solutions/) · In development

> This showcase repository describes the product, whose source code is private and is not included here; *Wildfire Cost Causation* is a working name.

---

## What it is

Wildfire costs have become a major part of what electric utilities ask their customers to pay: mitigation, insurance, and the consequences of fires. Utilities must decide where and when to spend to reduce the risk, just as every rate case must decide how the costs are shared among customers. Without evidence about where the risk actually sits on the system, what each measure would do about it, and whose service depends on each facility, those decisions fall back on broad averages.

Wildfire Cost Causation is software that utilities run on their own machines, estimating wildfire risk on each of their transmission and distribution facilities from historical evidence. It shows where, when and how to invest to reduce that risk and what the plan does to rates. The software then turns the result into revenue-allocation and rate-design evidence for a rate case, with every result reproducible and every policy choice stated openly.

## The modules

| | |
|---|---|
| **Risk** | The Risk module estimates wildfire risk for each pole, segment of line and circuit-mile, by cause, from the utility's own history and public records, with its uncertainty. It also prepares a report for the utility's own insurance renewal, which states the risk but does not state any price. |
| **Rate Case** | The Rate Case module has two halves that work together. *Revenue Requirements* shows where, when and how to invest to reduce wildfire risk, drawing on a library of mitigation measures to find the portfolio that does the most within the budget and the limits on crews, permits and supplies. It lays that portfolio out as a multi-year schedule and carries the plan's cost through to each class's rates. *Rate Design* connects costs to the customers whose service depends on each facility, allocates the authorized revenue requirement so that it reconciles exactly, and evaluates rate-design options and their bill impacts. |
| **Operations** *(later)* | The Operations module shows each segment's fire risk now and over the coming days, using the same calibrated model fed with live conditions. It presents how familiar today's conditions are to the model as a measure of confidence, with risk levels calibrated to actual fires rather than to past shutoff decisions. The module advises, while the utility sets the levels at which it acts. |

Each module runs on its own and can take its inputs from another module, from the utility's own systems or from another vendor's model. Utilities can adopt one module at a time or use them together in place of a set of separate tools.

### The interactive planner

Planners build and edit an investment plan on a map and a timeline, locking projects and changing limits as they go. They watch wildfire risk, shutoff hours, cost and each class's rate impact update with every change while comparing plans side by side. Those instant figures are always labeled as estimates, with their error; only a full, verified run of a settled plan can go into a filing.

### What-if testing

Planners can test a change to the utility's lines and equipment in the model and see the risk reduction it would bring, whether the change moves a line underground, covers a conductor, strengthens poles, widens vegetation clearance or alters protection settings. Each result can be traced back step by step, so the planner can see why the model gives its answer. Every effect is color-coded by the strength of the evidence behind it, leaving the utility to decide how to use it. Machine learning provides instant answers, suggests where an upgrade would work best and what to try, and warns when a question falls outside the model's experience, although it does not set any result by itself. Testing a physical change on our own model requires the Risk module.

### How the model keeps improving

The Risk model is developed with a proprietary model-development mechanism that continuously and recursively improves its results to maximize accuracy. The mechanism is part of how we build and update the model; it is not part of the software a utility runs. Each improvement is adopted only after it has been tested on years and places in which it was not found. It then reaches utilities in a tested, versioned model update, while a run that has already been filed stays on the version it was filed with.

## Who it is for

The software is built for utility rate and risk analysts preparing rate cases, for wildfire mitigation and investment planners deciding where and when to spend, and for commission staff reviewing a utility's proposal. Intervenors and their consultants, who need to test a utility's numbers, can use it as well, as can consultants preparing cost-of-service studies.

## What it produces

- Wildfire risk is reported for each pole, each segment of line and each circuit-mile, broken down by cause.
- What-if results cover proposed changes to lines and equipment, each with its evidence level.
- Investment plans set out which measures to use, where and in which years, how much risk each removes for its cost, and what the plan does to each class's rates.
- Each customer class's share of responsibility for wildfire costs is reported with its uncertainty.
- The authorized wildfire revenue requirement is allocated in a way that reconciles to it exactly.
- Rate-design options are evaluated along with their bill impacts.
- Utilities also receive a report for their own insurance renewal.
- Exhibits and a reproducible record of every run are prepared, ready for use in testimony.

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

- The software does not make a finding of fault: every output states that customer cost responsibility is a cost-of-service allocation under an adopted methodology and not legal responsibility for an ignition.
- It does not decide recovery, since it takes the authorized revenue requirement as given and allocates it. Modeled harm to society informs the allocation but does not become a recoverable amount at any point.
- It is not yet an operational tool, because live risk and support for shutoff decisions belong to the later Operations module, which even then advises while the utility decides.
- It does not presume which customer class gains or loses, so its outcome is not predetermined.
- It is not a billing system either, producing tariff options and bill impacts for analysis rather than bills.

## Principles it is built on

- The software runs on the utility's own machines under the utility's own settings: how it uses the network, whether any data leaves the machine and whether it uses live data are the utility's choices. Under the defaults, which are the most protective, the software reaches only its maker's own service, for updates, license activation and crash reports that the user chooses to send. Under those defaults the software does not send anything else off the machine, while every model run works with the network cut off. It does not collect any usage statistics or let anything connect into a utility's machine. Inside the utility's own workspace the model uses its data at full precision; what goes outside, and in what form, is the utility's decision. Rather than refusing, the software warns about and labels sensitive data, recording every change of a setting in the utility's own log.
- Every module works fully on a single utility's own data, while learning across utilities, when it comes, will be optional and off by default.
- Every run writes a record of its inputs, settings and random seeds that lets any licensed party regenerate the same results exactly.
- Ratemaking choices belong to the parties and the commission: each one is recorded with the run and reported apart from the modeled result.
- Results come with their uncertainty, separating the randomness of fire itself from uncertainty in the model.
- Commission staff and the parties to a proceeding can obtain review licenses and inspect the source code under a confidentiality agreement.
- The software is built to SOC 2's security requirements and to be validated against published science and public historical fire records, with every test reported, pass or fail.

## Built with

| | |
|---|---|
| Program | The desktop program for Windows and Linux, with a guided flow, a command line for batch runs and automation, and an interface that other software can call |
| Languages | Python, with Rust for the simulation's speed |
| Data | Only public and synthetic data during the build, while each utility's own data stays under its own settings |

## How it is kept trustworthy

The software is built with Claude Code under a written specification and process: planned milestones, an independent checkpoint at the end of each one, and automated guards that are each proven to catch the defect they guard against. The build has run five test suites from its start:

- The offline suite runs every test with networking cut off.
- The reproducibility suite repeats each run from its record and compares every output.
- The guard suite shows that each automated guard catches the defect it watches for.
- The privacy suite searches every file the program writes for planted test customers, who may appear only inside the encrypted customer files.
- The performance suite holds run time and memory to set budgets.

## Where it stands (December 2026)

Wildfire Cost Causation is in development, with a build that began in December 2026. So far the build has produced data import and quality checks, a demo utility made from public data, and the tracing of which customers depend on each line. Cost allocation, reconciliation and rate design are also built, working from outside or simple risk inputs until the risk model is ready. Calibrating the risk model on historical records is under way now, after which come the rest of the risk model and what-if testing, then the desktop application and a full demo study. The Risk and Rate Case modules are being built first, with Operations last. The software is not yet ready for use on a real utility's data.

---

### About this repository

This repository does not contain any of the product's source code; the product and its code are proprietary and confidential.
Copyright © 2026 Adam Hatefi. All rights reserved.
Questions and requests for early access can be sent through the contact page at [owrang.io/contact](https://owrang.io/contact/).
