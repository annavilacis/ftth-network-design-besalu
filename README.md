# FTTH Network Design & Deployment Planning — Besalú

An end-to-end XGS-PON fibre-to-the-home (FTTH) network design and deployment planning project for Besalú, Catalonia, Spain, developed as part of the Optical Networks course (2026–2027) at Universitat Pompeu Fabra.

The project combines access network engineering, geospatial design, optical power budget analysis, backhaul dimensioning, deployment planning and economic feasibility. It is an academic design proposal, not an installed commercial network.

## Project overview

| Design indicator | Proposed design |
| --- | ---: |
| Premises covered | 1,401 |
| Planned coverage | 100% of the defined FTTH perimeter |
| Access technology | XGS-PON |
| Optical distribution terminals (CTOs) | 207 |
| Distribution trees | 37 |
| OLT PON ports | 19 |
| Longest access path | 3.98 km |
| Backhaul to Olot | 19.74 km |
| Estimated passing CAPEX (excluding VAT) | €296,315 |
| Estimated passing cost per premises | €212 |

Figures correspond to the final group submission.

## Technical design

- Cadastre-based estimation of residential, commercial and public premises across five deployment zones.
- Geospatial planning of central office, CTO service areas, splice closures, feeder and distribution routes.
- XGS-PON splitting architecture using 1:2 × 1:8 × 1:8 splitting, with a dedicated 1:64 tree where appropriate.
- OLT port dimensioning, fibre allocation, and downstream and upstream optical power budget calculations.
- Design-stage optical acceptance checks for all 37 distribution trees.
- Dark-fibre backhaul to Olot, comparison of 10GBASE-LR and 10GBASE-ER optics, and capacity dimensioning.
- Evaluation of a future 50G-PON upgrade using the same optical distribution network.

## Individual contribution

**Anna Vilacís Sala — Chief Technology Officer (CTO), academic project role**

My responsibilities included the design of the FTTH access network, cadastral perimeter definition, network mapping, selection of the central office, splitting and port allocation, optical acceptance analysis, backhaul design and future upgrade planning.

I produced the network design section of the final report, the design workbook and the KMZ map. I also coordinated the technical quantities and capacity requirements with the team's operational and financial design.

The remaining project work was developed collaboratively with the COO and CFO/CMO, as documented in the final report and presentation.

## Project deliverables

### Technical design

| File | Contents |
| --- | --- |
| [Network map](network-design/network-map.kmz) | Interactive geospatial representation of premises, zones, central office, terminals, service areas, closures, cables and backhaul. |
| [Design workbook](network-design/design-workbook.xlsx) | Design parameters, splitting plan, port allocation, feeders, closures and fibre assignment. |

### Deployment and planning

| File | Contents |
| --- | --- |
| [Measurements](planning/measurements.xlsx) | Route measurements and quantities for the budget. |
| [Budget](planning/budget.xlsx) | Bill of materials, unit prices, design inputs and estimated deployment costs. |
| [Gantt schedule](planning/gantt-schedule.xlsx) | Deployment work packages, crew calculations and project schedule. |

### Business feasibility

| File | Contents |
| --- | --- |
| [Business plan](business/business-plan.xlsx) | Demand assumptions, revenue and cost projections, base/upside/downside scenarios and sensitivity analysis. |

### Documentation

| File | Contents |
| --- | --- |
| [Final report](docs/final-report.pdf) | Comprehensive project documentation, including technical design, optical calculations, business case, regulation, and individual role memos. |
| [Presentation](docs/presentation.pdf) | Executive and technical summary of the proposed deployment. |

## How to explore

- Open the KMZ file with Google Earth or compatible GIS software to explore the proposed physical network.
- Open the Excel workbooks to inspect the calculations, design assumptions, budget and deployment schedule.
- Read the final report for the methodology, detailed calculations, assumptions and sources.
- Start with the presentation for an overview of the project.

## Academic context and limitations

The eight deliverables are the original collaborative submission, preserved with their content, formatting and formulas unchanged. The design is based on academic assumptions and desktop planning. Selected infrastructure and site assumptions require verification in the field before any real deployment. The optical and financial results are those reported in the coursework; no independent recalculation or field validation is claimed.
