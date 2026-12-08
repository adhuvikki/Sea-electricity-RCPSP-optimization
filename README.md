# Resource-Constrained Project Scheduling Optimization for Offshore Wind Projects

**Master's Thesis – Norwegian University of Life Sciences (NMBU)**

Python implementation of the Resource-Constrained Project Scheduling Problem (RCPSP) using Google OR-Tools CP-SAT, with a case study of the offshore wind project *Sea Electricity* and supplementary validation tests on historical construction projects.

## 1. Project Overview

This repository contains the optimization models and computational analyses developed for a master's thesis on resource-constrained project scheduling.

The primary objective is to investigate how mathematical optimization can improve historical project schedules and how changes in resource availability, activity durations, material deliveries, weather conditions, and other constraints affect project completion and schedule stability.

The main case study is **Sea Electricity (C2012-08)**, a historical offshore wind construction project included in the DSLIB project scheduling database maintained by the Operations Research & Scheduling Research Group at Ghent University.

The study does not develop a new optimization algorithm. Instead, it applies established RCPSP formulations and constraint programming techniques to historical project data.

The repository also contains a general-purpose RCPSP model tested on three additional historical construction projects.

## 2. Research Objectives

The study investigates five principal questions:

1. To what extent can RCPSP-based optimization reduce project completion time compared with a historical schedule?
2. Which resources and activities have the greatest influence on project duration?
3. How do changes in activity durations and delayed activity availability affect the project schedule?
4. How do material delivery delays and weather-related restrictions affect project completion and schedule adjustments?
5. Under which economic assumptions can the value of shorter project duration justify additional resource capacity?

These questions are addressed using mathematical optimization, sensitivity analysis, deterministic scenario analysis, and illustrative economic calculations.

## 3. Optimization Methodology

The models are implemented in Python using **Google OR-Tools CP-SAT**.

Activities are represented by interval variables, and the optimization accounts for:

- Activity durations and precedence relationships
- Finish-to-Start (FS), Start-to-Start (SS), Finish-to-Finish (FF), and Start-to-Finish (SF) relationships
- Renewable resource capacity constraints
- Project-specific working calendars
- Earliest-start restrictions
- Alternative resource capacities and activity durations

The primary objective is to minimize project completion time (*makespan*).

A secondary optimization minimizes the sum of absolute differences between optimized activity start times and the historical baseline schedule while maintaining the optimal makespan.

The Sea Electricity case study additionally incorporates scenario-specific scheduling constraints and lexicographic objectives for selected material and weather analyses.

Solver status, objective bounds, optimality gaps, and schedule feasibility checks are used to assess solution quality.

**Mathematical optimality refers to the implemented model and its assumptions. It does not establish that a schedule is fully feasible under all real-world operational conditions.**

## 4. Repository Structure

```text
Sea-electricity-RCPSP-optimization/
├── data/
│   ├── C2012-08 Sea Electricity.xlsx
│   ├── C2011-04 Railway Station Sint-Joost.xlsx
│   ├── C2011-10 Building a House.xlsx
│   ├── C2013-06 Government Office Building.xlsx
│   └── Value_stream_mapping_vind_v14.xlsx
│
├── notebooks/
│   ├── Sea_Electricity_Model.ipynb
│   ├── General_RCPSP_Model.ipynb
│   └── examples/
│       ├── Building_a_House.ipynb
│       ├── Government_Office_Building.ipynb
│       └── Railway_Station_Sint-Joost.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

### Main Notebooks

**Sea_Electricity_Model.ipynb**

The main offshore wind case study, including project schedule optimization, resource and duration sensitivity analysis, material delivery delays, weather-constrained installation planning, and economic assessment.

**General_RCPSP_Model.ipynb**

A reusable RCPSP implementation designed to read different historical DSLIB project datasets using a common modeling framework.

### Example Notebooks

The `notebooks/examples/` directory contains documented executions of the general RCPSP model for:

- Building a House (C2011-10)
- Government Office Building (C2013-06)
- Railway Station Sint-Joost (C2011-04)

Each example preserves results for its corresponding dataset.

## 5. Sea Electricity Case Study

The Sea Electricity dataset includes 467 activity rows. After removing 30 work breakdown structure summary rows, 437 activities are included in the optimization model.

The processed scheduling model contains:

| Parameter | Value |
|---|---:|
| Modeled activities | 437 |
| Precedence relationships | 673 |
| Finish-to-Start relationships | 518 |
| Start-to-Start relationships | 155 |
| Resource categories used | 26 |
| Active working hours per day | 16 |

### Main Optimization Results

| Measure | Result |
|---|---:|
| Historical project duration | 468.042 calendar days |
| Optimized project duration | 465.667 calendar days |
| Reduction in project duration | 2.375 calendar days |
| Percentage reduction | 0.507% |
| Optimized makespan | 7,456 model periods |
| Primary solver status | OPTIMAL |
| Secondary solver status | OPTIMAL |
| Total absolute start-time deviation | 23.25 project working days |

The optimized schedule achieves a modest improvement in overall completion time under the original resource capacities.

The secondary optimization identifies a schedule with minimum aggregate start-time deviation among schedules with the same optimal project duration.

## 6. Sensitivity and Scenario Analyses

The Sea Electricity model includes the following analyses.

### Resource Capacity Sensitivity

Individual and simultaneous resource capacity adjustments are evaluated to identify scheduling bottlenecks.

A doubling of commissioning-team capacity reduces the optimized project duration by 60 project working days in the reference scenario.

### Activity Duration Sensitivity

Activity durations are adjusted globally and individually to evaluate their influence on makespan and schedule changes.

The individual sensitivity analysis evaluates all 437 activities.

### Delayed Activity Availability

Selected activities and all individual activities are tested with additional earliest-start restrictions.

These analyses distinguish between delays that can be absorbed by the schedule and delays that extend project completion.

### Material Delivery Delays

Two delivery-related scenarios are investigated:

**Steel tubulars:** Additional waiting time is introduced through the precedence relationship between tubular procurement and jacket-section assembly.

**Wind turbine blades:** Additional waiting time is introduced between blade-related production and transport activities.

These changes represent hypothetical scheduling scenarios rather than documented historical delivery disruptions.

### Weather-Constrained Installation

Jacket foundation installation activities are evaluated under significant wave-height thresholds of:

- 1.0 m
- 1.2 m
- 1.5 m

The weather analysis uses historical ERA5-Ocean wave-height data accessed through the Open-Meteo Marine API for a location near Thornton Bank.

Each affected installation requires a continuous weather window satisfying the specified threshold.

**An internet connection and API availability are required when retrieving weather data.** Re-running the analysis may depend on the external provider's continued availability and the returned historical data.

### Economic Assessment

The economic analysis investigates the relationship between project time savings and additional commissioning capacity.

For an illustrative alternative cost assumption, the calculated break-even value is 12,800 EUR per saved project working day in both analyzed delivery scenarios.

These calculations are hypothetical. They are not a complete project profitability analysis and do not establish actual additional procurement costs for commissioning capacity.

## 7. General RCPSP Model – Additional Projects

The general-purpose implementation was tested using three additional historical datasets.

| Project | Historical duration (calendar days) | Optimized duration (calendar days) |
|---|---:|---:|
| Building a House | 312.292 | 311.292 |
| Government Office Building | 553.375 | 500.375 |
| Railway Station Sint-Joost – reported capacity | 243.375 | 257.375 |
| Railway Station Sint-Joost – baseline-inferred capacity | 243.375 | 243.375 |

The reported optimization results achieved `OPTIMAL` solver status in the documented runs.

For Railway Station Sint-Joost, the historical schedule exceeds the resource capacities recorded in the dataset. The model therefore also evaluates an alternative scenario using resource capacities inferred from maximum concurrent historical resource usage.

These inferred capacities are alternative modeling assumptions, not verified historical resource availability.

The additional projects demonstrate the model's technical applicability to different project structures and calendars. They do not establish that the quantitative improvements achieved in Sea Electricity generalize to other projects.

## 8. Installation

### Requirements

- Python 3
- Jupyter Notebook or Visual Studio Code with the Jupyter extension
- The Python packages specified in `requirements.txt`

### Clone the Repository

```bash
git clone https://github.com/adhuvikki/Sea-electricity-RCPSP-optimization.git
cd Sea-electricity-RCPSP-optimization
```

### Create a Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

The activation command above is for macOS and Linux.

### Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### Start Jupyter

```bash
jupyter notebook
```

Alternatively, open the cloned folder in Visual Studio Code and select the virtual environment as the notebook's Python kernel.

## 9. Running the Models

### Sea Electricity Model

Open:

`notebooks/Sea_Electricity_Model.ipynb`

Ensure that the following input files are accessible in the repository's `data/` directory:

- `C2012-08 Sea Electricity.xlsx`
- `Value_stream_mapping_vind_v14.xlsx`

Run the notebook from beginning to end using **Restart Kernel and Run All Cells**.

The notebook contains both the main scheduling model and the additional scenario analyses.

Some analyses may require substantially more computation than the baseline optimization.

### General RCPSP Model

Open:

`notebooks/General_RCPSP_Model.ipynb`

Select the desired project dataset using the `file_path` configuration variable in the first code section.

The model reads the corresponding project's scheduling information and performs optimization, validation, and sensitivity analyses.

### Reproducing the Documented Examples

Open the relevant notebook in:

`notebooks/examples/`

The example notebooks are configured for their respective projects and contain saved results from the documented runs.

To reproduce a result, select the appropriate Python kernel and execute the notebook from beginning to end.

### File Path Configuration

Input files are stored in the repository's `data/` directory.

The notebooks use a project-root lookup mechanism to identify the repository root and construct file paths relative to the data directory.

Confirm that this configuration has been applied to all notebooks before executing them from a different working directory.

## 10. Data Sources

The primary scheduling datasets originate from the **DSLIB historical project scheduling database** maintained by the Operations Research & Scheduling Research Group at Ghent University.

Supporting information used in the Sea Electricity analyses includes:

- Historical project schedules and resources from DSLIB
- Supplementary material-cost reference data
- Historical wave-height data from ERA5-Ocean through Open-Meteo
- Published technical and economic literature for selected material and installation assumptions

The supplementary material-cost workbook is used as a separate reference dataset and should not be interpreted as a complete project-specific bill of materials for Sea Electricity.

Source data remain attributable to their respective providers. Any redistribution of source files must comply with their original licenses and usage conditions.

## 11. Verification and Reproducibility

The models perform several technical checks:

- Historical baseline schedule feasibility
- Activity duration consistency
- Precedence relationship compliance
- Resource capacity compliance
- Solver status and objective-bound inspection
- Repeated optimization runs
- Scenario-specific feasibility checks

Results reported as `OPTIMAL` are optimal for the implemented mathematical formulation under the corresponding scenario assumptions.

Runtime measurements, solver search behavior, and some selected activity start times may differ between environments or solver versions.

The reported quantitative findings are based on the datasets, model configurations, and saved results used in the master's thesis.

## 12. Limitations

This research has several important limitations.

- The primary analysis uses a single historical offshore wind project.
- Activity durations and resource requirements are treated as deterministic within each scenario.
- Material disruptions are represented through specified scheduling constraints.
- Weather limitations are evaluated using defined wave-height thresholds rather than a complete offshore operational simulation.
- The economic calculations are illustrative and do not constitute a full investment or profitability assessment.
- Mathematical optimality does not guarantee operational feasibility in a real offshore construction environment.
- Further industrial validation would be needed before using the model as an operational planning tool.

The results should therefore be interpreted as **model-based evidence and decision-support insights**, not verified counterfactual outcomes from the actual historical project.

## 13. Academic Context

This repository accompanies a master's thesis at the Norwegian University of Life Sciences (NMBU).

The thesis examines resource-constrained project scheduling, schedule stability, resource bottlenecks, uncertainty scenarios, and economic trade-offs in offshore wind construction.

The repository is intended to improve transparency and computational reproducibility of the research.

## 14. Use and Attribution

If you use or adapt the model, please acknowledge the original research and cite the relevant data providers and published sources.

The software and source datasets may be subject to different licensing conditions. See the repository license and the respective source providers' terms for applicable permissions.
