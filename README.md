# CALIBER

**CALIBER (Calibrated Asset-Level Ignition, Burn and Expense Responsibility) provides electric utilities with wildfire risk, investment planning and cost-causation evidence, in modules that work alone or together.**

By **Adam Hatefi** · [Owrang Solutions](https://owrang.io/solutions/) · In development

> This showcase repository describes the product, although its source code is private and is not included here.

---

## What it is

Wildfire costs have become a major part of what electric utilities ask their customers to pay: mitigation, insurance, and the consequences of fires. Utilities must decide where and when to spend to reduce the risk, just as every rate case must decide how the costs are shared among customers. Without evidence about where the risk actually sits on the system, what each measure would do about it, and whose service depends on each facility, those decisions fall back on broad averages.

CALIBER is software that utilities run on their own machines, estimating wildfire risk on each of their transmission and distribution facilities from historical evidence. It shows where, when and how to invest to reduce that risk and what the plan does to rates. The software then turns the result into revenue-allocation and rate-design evidence for a rate case, with every result reproducible and every policy choice stated openly.

## The modules

The modules are sold as CALIBER Risk, CALIBER Rate Case and, later, CALIBER Operations. All three rest on one calibrated wildfire model, which the Risk module runs. Each module can also run on its own, taking its inputs from another module, from the utility's own systems or from another vendor's model, so that utilities can adopt one at a time or use them together in place of a set of separate tools.

| Module | What it does |
|---|---|
| **CALIBER Risk** *(the model at the center)* | CALIBER Risk estimates wildfire risk for each pole, segment of line and circuit-mile, broken down by cause, from the utility's own history and public records. It reports that risk as expected annual loss, ignition frequency, the probability of an escaped fire and tail measures for bad years, each with its uncertainty, and compares any proposed change with the baseline on the same simulated years and random draws. One full simulation stores its results by segment, year and measure, which the planner recombines instantly; every measure's effect and every what-if answer come from its paired runs, while its simulated losses become the allocation weights in Rate Design. It also prepares a report for the utility's own insurance renewal, which states the risk but does not state any price. |
| **CALIBER Rate Case** | The Rate Case module has two halves that work together. *Revenue Requirements* plans where, when and how to invest, through a measure library, an optimizer that works across the model's uncertainty, the interactive planner and what-if testing, with each measure's effect taken from the Risk module's paired runs or, without that module, from effects that the utility or another vendor supplies. It carries the chosen plan's cost into yearly revenue requirements, kept apart from authorized amounts. *Rate Design* tests cost causation for each cost pool, allocates the authorized revenue requirement with the Risk module's simulated losses as weights, compares that allocation with the established methods and designs rate options within each schedule, along with their bill impacts. |
| **CALIBER Operations** *(later)* | CALIBER Operations shows each segment's fire risk now and over the coming days, using the same calibrated model fed with live conditions. It presents how familiar today's conditions are to the model as a measure of confidence, with risk levels calibrated to actual fires rather than to past shutoff decisions. The module advises, while the utility sets the levels at which it acts. |

### Planning where to invest

The measure library includes covered conductor, undergrounding, protection settings, vegetation programs, inspection frequency, equipment replacement, sectionalizing devices, monitoring, shutoff rules and any product the utility enters. Each measure carries the variables it changes or its own estimated effect by cause, with its uncertainty, source and evidence level. Each also carries its cost, lifetime, lead time, where it can be applied and how it interacts with other measures.

The optimizer chooses the measures, places and years that remove the most risk within the yearly budget and the limits on crews, lead times and supplies, holding fixed any project the planner locks. It optimizes across the model's parameter draws rather than only their average, reporting how often the chosen plan stays the best or near-best across them. Its curve of risk reduction against spend shows the plan at each budget. Before a choice stands, the chosen plan and the runner-up are each frozen and tested again on simulated years that were not used to choose either plan, and under the low end of each less-proven effect they rely on; a margin that does not survive is reported as a tie. Wildfire loss, shutoff hours and customer-hours without service are reported separately and combined only with explicit weights.

### The interactive planner

In the desktop program, the Revenue Requirements half opens on a map and a timeline, where the map shows circuits by expected and bad-year risk and any segment's candidate measures with their effects. Planners add, move, remove or lock projects, set limits and ask the optimizer to fill in the rest, while a slider moves along the curve of risk reduction per dollar. Wildfire risk, shutoff hours, cost and each class's rate impact update as the plan changes, answered instantly from the Risk module's stored results and always labeled as estimates with their error. Plans can be compared side by side, with any recommendation explained by the mechanisms, conditions and segments behind it. Only a full, verified run of a settled plan can go into a filing, with each plan pinned to the model version it was made on.

### What-if testing

Each what-if trial is a named, saved change to one span, pole, circuit or set of lines, recording the variables changed, the cost and the case it is compared with. The Risk module answers it instantly where its stored results allow and by a full run otherwise, for an average year and a bad one. Each answer gives the risk removed, with its range and evidence level, anything the change makes worse, customer-hours without service, the cost per unit of risk removed and the effect on each class's bills, shown beside leaving the line as it is, covered conductor and undergrounding. Trials can also be asked backward: how much change a target needs, what cost would beat another measure, or where on the system a change would help most.

Each result can be traced link by link (sag, contacts, faults, ignitions, losses) to show why the risk changed, followed back to the first variable the utility can control, and repeated under small perturbations to show whether a benefit is real or chance. Every effect is color-coded by the strength of the evidence behind it, leaving the utility to decide how to use it. Machine learning provides instant answers, suggests where an upgrade would work best and what to try, and warns when a question falls outside the model's experience, although it does not set any result by itself. Once a utility adopts a project, CALIBER keeps its verified prediction link by link and compares it with what actually happens after the work is done.

### Cost causation

For each cost pool, the Rate Design half establishes who must be served for the cost or risk to exist, how much of the pool varies with what customers do, and how the rest is divided. Who must be served comes from the network trace, which identifies the customers whose service depends on each facility. The software separates service-related responsibility, for infrastructure that must exist or stay energized to provide service, from incremental responsibility, for changes in risk or cost that additional demand or particular operating behavior causes, which it measures against counterfactual runs. Short-run and long-run counterfactuals are stored, reported and used separately, since a drop in demand may change today's operating conditions without removing a shared facility.

The candidate drivers are access to service, required capacity, a facility's local peak loading, operating conditions (such as de-energization and protection settings), the relationship between loading and ignition hazard (sag into vegetation, conductor annealing and failures under overload), energy throughput and time-weighted use of the facility. Energy throughput, the driver implicit in an equal-cents-per-kWh allocation, is tested like any other, because CALIBER does not assume that wildfire risk rises in proportion to energy delivered.

Drivers are tested by a cross-sectional model of events against energized exposure, by comparing each facility's event hours with matched control hours for drivers that vary over time, and by a documented engineering mechanism, which an analyst must write because the software cannot generate one. Without such a mechanism, a driver cannot be labeled empirically driven. Each result is recorded as supported, not supported, inconclusive or not tested; a test that lacks the data it needs is recorded as not tested, with its reason, instead of passing by default.

Whatever remains after any supported incremental part is divided by a shared-cost convention (access, capacity, local peak, flow, energy or a declared mix), which is a policy choice recorded with the run and reported separately. The software's coverage check counts the customers who would receive a zero share under the chosen convention, such as a net-zero solar customer under an energy-based one. Where long-run counterfactuals exist, an optional incremental-cost test shows whether each schedule's allocation covers at least its long-run incremental responsibility, which identifies any schedule that another subsidizes.

### Allocation and rate design

The chosen plan's capital and expense become yearly revenue requirements, using the utility's own project figures where it has them and otherwise a built-in calculation from its return, taxes and depreciation, marked as an estimate. Proposed and estimated amounts are kept apart from authorized ones and carried separately through allocation and rate design to bill impacts by schedule and class.

Allocation uses the Risk module's simulated losses as weights, computed simulation by simulation, and reconciles every pool to its authorized revenue requirement exactly, in decimal arithmetic. For each pool and in total, it compares the cost-causation result side by side with equal cents per kWh, equal percentage of marginal cost (EPMC), demand-based allocation on coincident or non-coincident peak, customer count and the currently adopted allocation. All of these use the same revenue requirement and test-year determinants, so the differences come only from the method. Between two plans, each class's change is split into what comes from the size of the revenue requirement, from the class's share of it and from each adjustment.

Within each schedule, rate design finds the split among charges (such as customer, demand and energy charges) that best matches each customer's modeled responsibility, within declared bounds such as a statutory limit on fixed charges. It reports how well each design aligns, including the intraclass transfer: the dollars that some customers would pay above their modeled responsibility, equal to the dollars that others pay below it. It also tests whether existing billing determinants are adequate, treats distributed generation, storage and demand response explicitly, and produces each option's bill impacts as evidence rather than as a final tariff.

### How the model keeps improving

The Risk model is developed with a proprietary model-development mechanism that continuously and recursively improves its results to maximize accuracy. The mechanism is part of how we build and update the model; it is not part of the software a utility runs. Each improvement is adopted only after it has been tested on years and places in which it was not found. It then reaches utilities in a tested, versioned model update, while a run that has already been filed stays on the version it was filed with.

## Who it is for

The software is built for utility rate and risk analysts preparing rate cases, for wildfire mitigation and investment planners deciding where and when to spend, and for commission staff reviewing a utility's proposal. Intervenors and their consultants, who need to test a utility's numbers, can use it as well, as can consultants preparing cost-of-service studies.

## What it produces

- Wildfire risk is reported for each pole, each segment of line and each circuit-mile, broken down by cause.
- Baseline, mitigated and remaining risk for every measure is reported with the paired risk reduction and its interval.
- The curve of risk reduction against spend shows the best plan at each budget.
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
  R["CALIBER Risk<br/>calibrated, simulated risk<br/>by pole, segment and cause"]
  subgraph RC["CALIBER Rate Case"]
    PL["Planner and<br/>what-if testing"] --> RR["Revenue Requirements<br/>the plan's cost by year"]
    RR --> RD["Rate Design<br/>cost responsibility,<br/>allocation, rate design"]
  end
  R -- "stored results by<br/>segment, year and measure" --> PL
  R -- "simulated losses as<br/>allocation weights" --> RD
  RD --> T["Testimony and<br/>commission review"]
  X["Other models and the<br/>utility's own systems"] -.-> PL
  X -.-> RD
  R -.-> OP["CALIBER Operations (later)<br/>live risk"]
```

## For modelers: how it works inside

The model runs as seven layers, each with its own model in the software and each able to take another model's results instead, through documented exchange formats. Every layer is validated against its own evidence before the chain is validated end to end, so that an error in one layer cannot hide behind compensation in another.

| Layer | What it does |
|---|---|
| **1 · Historical calibration** | It estimates, from the utility's own records and with their uncertainty, the rates of equipment failures and contacts against energized exposure, the probability that each event becomes an ignition, and the effects of mitigation, pooling information across comparable assets. |
| **2 · Stochastic simulation** | It generates many full modeled years of weather, fuel, equipment, operations, failures, contacts and ignitions from the calibrated relationships, forming the Monte Carlo core of the model. |
| **3 · Fire spread and consequences** | Each simulated ignition spreads across the landscape from fuels, weather, terrain and the built environment alone, because the spread code is barred from reading anything about the electric network. Its consequences then become losses for each simulated year. |
| **4 · Network attribution** | It traces service from each facility to the customers who depend on it, working out in what proportion they depend on each network element under each configuration and dispatch case. |
| **5 · Cost causation** | For each cost pool it establishes who must be served for the cost or risk to exist, how much of the pool varies with what customers do (tested against history and against counterfactual runs), and how the rest is divided under a declared shared-cost convention. |
| **6 · Allocation** | It builds cost pools and responsibility indices from the simulated losses, allocates each authorized revenue requirement to customers, schedules and classes, compares allocation methods side by side and reconciles every pool exactly. |
| **7 · Rate design** | It designs the part of each schedule's rates that recovers that schedule's share of the wildfire revenue requirement, producing tariff options and their bill impacts as evidence rather than as a final tariff. |

Its public inputs include NOAA's High-Resolution Rapid Refresh weather analyses, LANDFIRE fuels and topography, and public historical fire records, which it combines with the utility's own GIS, outage, customer and power-flow extracts.

### Methodological guardrails

Every run records in its manifest that each of these checks ran:

- Assets that have not recorded an ignition are not treated as having zero risk, because the calibration pools information across comparable assets.
- Hours when a line was de-energized are removed from its exposure, so that the absence of an ignition during a shutoff does not count as evidence of low risk.
- Loss measures in different units or from different perspectives are combined only through explicit weights.
- Costs that are already assigned are weighted again by a risk score only under an explicit rule that prevents double counting.
- Each customer's share of a loss is computed simulation by simulation rather than as an average share multiplied by an average loss.
- Tail measures are drawn from whole-system outcomes in each simulated year, not by summing individual assets' percentiles.
- Weighted estimators are used whenever scenario weights differ.
- Modeled societal harm, the utility's financial exposure and authorized recovery stay separate, with only authorized amounts allocated as money.
- Short-run and long-run counterfactuals stay separate, each with its declared horizon.
- Every cost pool reconciles exactly to its authorized revenue requirement in decimal arithmetic, with an estimated pool kept apart from authorized ones.

### Validation

- Tier 1 verifies the fire-behavior equations against values computed by hand from their primary sources and against the U.S. Forest Service's reference tools (BehavePlus and Behave7, FlamMap), along with analytic cases such as a fire's shape under constant wind on flat ground and convergence as the grid is refined.
- Tier 2 hindcasts the model against public historical fire records on held-out years and areas, which are fixed in a hashed file before any result on them is computed. Calibration cannot read those held-out records, which an automated guard confirms.
- Tier 3 compares the model's results with published benchmark studies.
- Every acceptance threshold is a recorded setting that may not change in the same commit as the model change it would let pass. Every result is reported, pass or fail, with relative and absolute accuracy shown separately.

### Reproducibility and integrity

- Every run writes a manifest of its inputs, settings, policy choices, model version and the seeds of every random draw, which the licensee can seal with its own Ed25519 signing key.
- Runs with the same key produce the same output hashes, with outputs bit-identical on Windows and Linux.
- Money is computed in decimal arithmetic, so every allocation reconciles to the cent.

### Security and the software supply chain

- Only one component of the program can open a network connection, over HTTPS alone and only to the hosts named in the release's signed configuration. Tests capture every byte it sends to the maker's service and fail on any field beyond the documented ones.
- Exports to anyone outside the utility's workspace pass minimum-cell suppression by default, so that small groups of customers cannot be singled out.
- The installers are signed with Ed25519, while the product itself carries only permissively licensed code, without any GPL or AGPL code linked into it.
- Every dependency is pinned to an exact version published at least two weeks earlier, with lock files committed. The build's license check reads each third-party file's own license, keeping out any code the product may not carry.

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

The software is built under a written specification and process: planned milestones, an independent checkpoint at the end of each one, and automated guards that are each proven to catch the defect they guard against. The build has run five test suites from its start:

- The offline suite runs every test with networking cut off.
- The reproducibility suite repeats each run from its record and compares every output.
- The guard suite shows that each automated guard catches the defect it watches for.
- The privacy suite searches every file the program writes for planted test customers, who may appear only inside the encrypted customer files.
- The performance suite holds run time and memory to set budgets.

## Where it stands (December 2026)

CALIBER is in development, with a build that began in December 2026. So far the build has produced data import and quality checks, a demo utility made from public data, and the tracing of which customers depend on each line. Cost allocation, reconciliation and rate design are also built, working from outside or simple risk inputs until the risk model is ready. Calibrating the risk model on historical records is under way now, after which come the rest of the risk model and what-if testing, then the desktop application and a full demo study. The Risk and Rate Case modules are being built first, with Operations last. The software is not yet ready for use on a real utility's data.

---

### About this repository

This repository does not contain any of the product's source code; the product and its code are proprietary and confidential.
Copyright © 2026 Owrang Studios Inc. All rights reserved.
Questions and requests for early access can be sent through the contact page at [owrang.io/contact](https://owrang.io/contact/).
