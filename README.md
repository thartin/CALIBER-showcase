# Wildfire Cost Causation

**Modeling software that traces wildfire-related costs back to their causes, as evidence for electric rate cases.**

By **Adam Hatefi** · [Owrang Solutions](https://owrang.io/solutions/) · In development

> This is a showcase repository. It describes the product; the source code is private and is not included here. *Wildfire Cost Causation* is a working name.

---

## What it is

Wildfire costs have become a major part of what electric utilities ask their customers to pay: mitigation, insurance, and the consequences of fires. In every rate case, someone has to decide how those costs are shared among customers. Without evidence about where the risk actually sits on the system and whose service depends on it, that decision falls back on broad averages.

Wildfire Cost Causation is desktop software that utilities run on their own machines. It estimates wildfire risk on a utility's transmission and distribution facilities from historical evidence, and connects that risk to the customers whose service depends on each facility. It then turns the result into revenue-allocation and rate-design evidence for a rate case, with every result reproducible and every policy choice stated openly.

## Who it's for

- **Utility rate and risk analysts** preparing rate cases.
- **Commission staff** reviewing a utility's proposal.
- **Intervenors and their consultants**, who need to test a utility's numbers.
- **Consultants** preparing cost-of-service studies.

## What it produces

- Wildfire risk for each facility, each segment of line and each circuit-mile.
- Each customer class's share of responsibility for wildfire costs, with its uncertainty.
- An allocation of the authorized wildfire revenue requirement that reconciles to it exactly.
- Rate-design options and their bill impacts.
- Exhibits and a reproducible record of every run, ready for testimony.

## How it fits in a rate case

```mermaid
flowchart LR
  U["The utility's own data<br/>facilities, network,<br/>customers, history"] --> W
  P["Public records<br/>fire, weather,<br/>landscape"] --> W
  W["Wildfire Cost Causation<br/>on the utility's own machines"] --> E["Rate-case evidence<br/>risk by facility, cost responsibility,<br/>revenue allocation, rate design"]
  E --> R["Testimony and<br/>commission review"]
  V["Vendor service<br/>updates and licenses only"] -.-> W
```

## What it is not

- **Not a finding of fault.** Every output states that customer cost responsibility is a cost-of-service allocation under an adopted methodology, never legal responsibility for an ignition.
- **Not a recovery decision.** It takes the authorized revenue requirement as given and allocates it. Modeled harm to society informs the allocation and never becomes a recoverable amount.
- **Not an operational tool.** It doesn't forecast fires for real-time operations or decide when to shut off power.
- **Not a predetermined outcome.** It doesn't presume which customer class gains or loses.
- **Not a billing system.** It produces tariff options and bill impacts for analysis, not bills.
- **Not a hosted service.** There is no cloud version.

## Principles it's built on

- **The utility's data stays on the utility's machines.** Every model run works with the network cut off. The program connects only to its maker's own service, and only for updates, license activation and crash reports the user chooses to send. It collects no usage statistics, and nothing ever connects into a customer's machine.
- **Reproducible.** Every run writes a record of its inputs, settings and random seeds that lets any licensed party regenerate the same results exactly.
- **Policy choices are explicit.** Ratemaking choices belong to the parties and the commission. Each one is recorded with the run and reported apart from the modeled result.
- **Uncertainty is shown, not hidden.** Results come with their uncertainty, separating the randomness of fire itself from uncertainty in the model.
- **Open to other models.** A utility or a party can bring results from its own or another model into any step and use the rest of the program around them.
- **Reviewable.** Commission staff and the parties to a proceeding can get review licenses and inspect the source code under a confidentiality agreement.
- **Tested in the open.** It is built to be validated against published science and public historical fire records, with every test reported, pass or fail.

## Built with

| | |
|---|---|
| Program | A desktop program for Windows and Linux with a guided flow, plus a command line for batch runs, multiple machines and automation |
| Languages | Python, with Rust for the simulation's speed |
| Data | Public and synthetic data only during the build; a utility's own data stays on its machines |

## How it's kept trustworthy

It is built with Claude Code under a written specification and process: planned milestones, an independent checkpoint at the end of each one, and automated guards that are each proven to catch the defect they guard against. Five test suites run from the start, covering:

- **Offline:** every test runs with networking cut off.
- **Reproducibility:** each run is repeated from its record and every output compared.
- **Guards:** each automated guard is shown to catch the defect it watches for.
- **Privacy:** every file the program writes is searched for test customers who must never appear.
- **Performance:** run time and memory are held to set budgets.

## Where it stands (December 2026)

**In development.** The build began in December 2026 and is in its first milestones. Nothing is ready for use on a real utility's data yet.

---

### About this repository

This repository contains no source code. The product and its code are proprietary and confidential.
Copyright © 2026 Adam Hatefi. All rights reserved.
Questions or early access: [owrang.io/contact](https://owrang.io/contact/)
