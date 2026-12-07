# From Systems Thinking to Systems Reasoning: AIM → ODA

**Turning a water utility's process assessment into explainable, operational decision support.**

This repository shows how the **Analysis and Improvement Methodology (AIM)** and the **[HMX Operations Decision Advisor (ODA)](https://marketplace.microsoft.com/en-us/product/wa200012569)** work together, using a worked example for a drinking-water **Booster Pump Station (BPS)** standard operating procedure (SOP).

It is written for:

- **Water and wastewater utilities**: asset managers, O&M supervisors, operations and engineering staff
- **Consultants** who run process-improvement, asset-management or digital-transformation engagements
- **Regulators and government agencies** interested in how operational decisions can be made traceable, consistent and reviewable

---

## The main idea

AIM is systems thinking applied to utility improvement: it helps an organization understand how its organization, workforce, processes, technology and change management interact, and where a process falls short. ODA takes the next step. It turns that understanding into **explicit, explainable reasoning that runs while the process operates**: it evaluates live operating data against the SOP's goals, flags the situations that put those goals at risk, and recommends the SOP response, with every step inspectable by a qualified operator.

> **AIM provides a framework for understanding and improving the system.**
> **ODA provides a mechanism for capturing your SOPs then reasoning about the system while it operates.**

## Application and use

Most improvement efforts focus on the process itself. The next step is realizing the process for improving the **quality, consistency and explainability of the decisions** that the process supports. That creates a clear distinction between:

- conventional digital transformation (digitizing existing work),
- AI-enabled automation (acting without transparent reasoning), and
- **explainable operational reasoning** (recommendations that are understandable, traceable and governable).

## How AIM and ODA fit together

| AIM foundation | ODA contribution |
| --- | --- |
| Understand processes | Reason within operational processes |
| Identify interdependencies | Evaluate their implications for decisions |
| Assess organizational maturity | Support decisions using available capabilities and knowledge |
| Design improved processes | Support better decisions during process execution |
| Manage organizational change | Make decision logic explicit, inspectable and governable |
| Improve organizational performance | Connect operational decisions to desired outcomes |

These are complementary roles. They describe how the two fit together, not a claim that every capability has been demonstrated in every setting.

### The progression

1. **Systems thinking**: understand how organizational elements interact.
2. **Process modeling**: describe how work and decisions are performed.
3. **Operational reasoning**: determine which actions are appropriate under specific conditions.
4. **Explainable decision support**: make recommendations understandable, traceable and governable.
5. **Continuous improvement**: use operational experience and outcomes to improve future decisions.

## How AIM accelerates an ODA build

The worked example shows that an AIM assessment already contains most of what an ODA application needs before it is built:

- **It settles the slow decisions up front.** Which process to model, who validates it, which goals matter and what failure costs are all settled in AIM Steps 1 and 2.
- **It maps directly onto the ODA SOP Map.** AIM process goals become ODA Goals, AIM KPIs become data columns, and the SOP's undocumented decisions become ODA Situations and Actions.
- **It provides a before-and-after baseline.** AIM measures maturity before ODA; ODA's Goal Scorecard and Action Recommender measure goal satisfaction during operation.

In the Booster Pump Station example (1,440 one-minute readings, 40 SOP data fields per row), the ODA map has one top-level Goal, three sub-Goals and nine Situations, each with a recommended Action. Satisfaction of the top-level goal is **95.5%** in the base scenario and **99%** once the recommended Actions are applied. All recommendations are advisory: a qualified operator or supervisor reviews them before acting.

## What's in this repository

| File | What it is |
| --- | --- |
| [`workbook/AIM_Select_Assess.xlsx`](workbook/AIM_Select_Assess.xlsx) | The AIM Step 1 (Select) and Step 2 (Assess) workbook for the Booster Pump Station SOP, the **AIM Summary Report** worksheet, the BPS operating data table and the ODA Scenario 1 outputs (SitRep, Risk/Benefit, Actions and Action Recommender). |
| [`docs/AIM_to_ODA_Narrative.docx`](docs/AIM_to_ODA_Narrative.docx) | *How AIM Data Accelerate the HMX Operations Decision Advisor*: the companion narrative that walks through the AIM Summary Report and traces each AIM finding to the ODA Goals, Situations and Actions that address it. |

The BPS operating data in the workbook is illustrative, not data from a specific utility.

### Getting started

1. Download the workbook and open the **AIM Summary Report** worksheet for the consolidated view.
2. Read the narrative alongside it; it is organized around the same seven sections.
3. To explore or run the ODA map yourself, install **[HMX Operations Decision Advisor](https://marketplace.microsoft.com/en-us/product/wa200012569)** from Microsoft Marketplace. The AIM worksheets work in Excel without it.

## HMX Operations Decision Advisor

ODA is an Excel add-in from HMX that runs an SOP Map (a cognitive map of Goals, Situations and Actions) directly against Excel tables. Its feature pages (SOP Builder, Goal Scorecard, Situation Explainer, and Causal Viewer) explain what fired, why, and what the SOP says to do next.

**Get it on Microsoft Marketplace:** https://marketplace.microsoft.com/en-us/product/wa200012569

## License and credits

Copyright © 2026 HMX Corporation and 9D Analytics. Released under the [MIT License](LICENSE).

The Analysis and Improvement Methodology (AIM) workbook was originally developed by Zdenko (Cello) Vitasovic.

HMX Operations Decision Advisor is an Excel Add-in created by HMX Corporation and can be used freely to explore SOP Maps.
