# Advanced project management

**Kevin Christopher Arunkumar** · Politecnico di Milano · MSc Mechanical Engineering · Team coursework, 2025-2026

Two planning decisions from our coursework. In a factory retrofit, overlapping the right activities shortened the modelled schedule by **112 working days**. In a five-sprint product plan, moving one story would have shifted a capacity problem into the next sprint.

[Factory retrofit](traditional/README.md) · [EnerGen Pulse](agile/README.md) · [My engineering portfolio](https://kevinchristopher.eu/) · [Team credits](CONTRIBUTORS.md)

## 1. Expanding a factory while production continues

Our team planned a **1,500 m² steel mezzanine** inside an operating automotive components factory. As the **mezzanine steelwork lead** in the case study, I planned Phase 2 work from procurement and site preparation through erection, decking and floor finishing.

| Schedule decision | Model result |
| --- | --- |
| Complete all 22 work packages in sequence | 453 working days |
| Overlap procurement with reinforcement and coordinate BIM work with installation | 341 working days, with 17 critical work packages |
| Difference between plans | **112 working days shorter (24.7%)** |

The €572,000 budget included €52,000 in contingency. The shorter schedule depends on the assumed overlaps. A project team would need to check site access, crew availability and safe sequencing before adopting it.

![Comparison of the 453-day sequential reference and the 341-day parallel schedule](traditional/assets/schedule-comparison.png)

[Review the critical path and Gantt chart](traditional/schedule/README.md) · [Inspect the schedule data](traditional/schedule/CPM-Validated-Schedule.csv) · [View the cost baseline](traditional/data/cost-baseline.csv)

## 2. Balancing five sprints for EnerGen Pulse

We proposed a household energy management platform for Italy and Spain. **I worked on the product vision exercise and sprint planning**, allocating 35 user stories worth 179 points across five two-week sprints.

The release had 200 points of capacity overall. **Sprint 4 still had 41 points against a capacity of 40.** Moving the five-point device consumption feature to Sprint 5 would bring that sprint to 44. The team would need to move another feature or reduce the release scope.

![Sprint points compared with the 40-point capacity of each sprint](agile/assets/sprint-capacity.png)

[Explore the product concept](agile/README.md) · [Review the sprint allocation](agile/data/sprint-story-assignments.csv) · [View the team presentation](agile/presentation/EnerGen-Pulse-Agile-Project-Presentation.pdf)

## Scope and attribution

Both cases are academic planning exercises. The figures describe scenarios, and the product screens are concept mockups. [Source notes](docs/source-notes.md) explain the schedule reconstruction, cost assumptions and sprint totals.

The [project teams](CONTRIBUTORS.md) jointly authored the coursework. Reuse requires the relevant authors’ permission and compliance with university and course rules. No open-source licence is granted for jointly authored material.
