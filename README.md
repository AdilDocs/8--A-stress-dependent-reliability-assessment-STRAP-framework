# STRAP source code

This folder has the code, input data and raw results for the paper "Stress-Dependent Failure and Repair Modeling for Composite Power System Adequacy Assessment".

# Setup

1- Use Python 3.11 or newer (we tested on 3.13), then run `pip install -r requirements.txt`.

2- The three test systems (IEEE 39, 57 and 118 bus) are the PGLib-OPF v23.07 case files in `data/`, taken from https://github.com/power-grid-lib/pglib-opf. The RTS-79 hourly load model and unit data are built into `data_sources.py`, so nothing else has to be downloaded.

3- Run every script from this folder. Raw outputs go to `results/`, the extra checks added in the revision go to `results/revision/`, and tables and figures go to `results/tables/` and `results/figures/`.

# Quick check without re-running anything

1- The `results/` folder already holds the raw outputs of the main runs and the storage planning runs, plus all the revision checks.

2- `python3 make_tables.py` and `python3 make_results_tables.py` rebuild Tables I to VIII (CSV and LaTeX) in `results/tables/` in a few seconds.

3- `python3 make_figures.py` redraws Figs. 2, 3 and 4 into `results/figures/`.

4- `python3 summarize_mttf.py` rebuilds the class summary of Table XI from `results/revision/mttf_1000.csv`, and `python3 rts_lole.py` prints the hourly and daily LOLE of RTS-79 used in Section IV-A.

5- Fig. 5, Table IX and Table X need the sensitivity and benchmark runs below, because their raw files are large and are not included.

# Running the experiments

1- `python3 run_main.py 1000`: the four model variants (conventional, stress-dependent failure only, stress-dependent repair only, proposed) on the three systems, 1000 years each, at HL-I and HL-II. It takes several hours on two cores. You can pick systems with `python3 run_main.py 1000 IEEE39,IEEE57`.

2- `python3 run_planning.py`: storage planning with jDE, standard DE, PSO and GA, 25 seeds each. It takes several hours.

3- `python3 run_sensitivity.py 1500`: sensitivity of the HL-I LOLE ratio to the LOLE target, kappa, gamma and the minimum-life fraction a, with 1500 paired years per point (about 2 hours).

4- `python3 run_benchmark_hl1.py 20`, `python3 run_benchmark_hl2.py` and `python3 run_benchmark_extra.py`: the known-truth benchmark with synthetic outage histories (true processes T0 to T3) and the comparison methods (Weibull, hour-of-day, seasonal, weather, two-level and load-dependent). Together they take about 4 to 5 hours.

# Checks added in the revision

1- `python3 check_mttf.py 1000`: simulates 1000 years of the conventional and proposed models with the same random numbers as Table IV, and records failures, in-service hours, repair times and stress at failure for every component. It writes `mttf_1000.csv` (about 10 s).

2- `python3 summarize_mttf.py`: summarizes `mttf_1000.csv` by system and class for Table XI. The per-component values are in `results/revision/supplementary_component_check.csv`, which is the supplementary file cited in Section IV-C.

3- `python3 check_availability.py`: estimates the availability A_k(t) from 1000 years and compares the availability-weighted mean stress at failure and mean hazard with Eqs. (11) and (13). The differences are at most 0.14% and 0.10%.

4- `python3 check_ties.py` then `python3 check_ties_saifi.py`: repeat 200 years with the tie-breaking order of Eq. (15) reversed. EENS and LOLE stay the same, while the bus split and SAIFI/SAIDI change (Section III-E). Each takes about 2 minutes.

5- `python3 compare_plans.py`: storage plans from the conventional and proposed training sets (best of 10 jDE runs, 1000 generations), tested out of sample on 300 years of each model and on 100 years with the full DC network. This gives Table XII (about 10 minutes).

6- `python3 check_57bus.py`: re-runs the 57-bus HL-II T1 benchmark (5 histories, 1000 years each) for STRAP, the load-dependent model and the true model with true parameters. This explains the 18.4% vs 9.1% result in Section IV-F (about 10 minutes).

7- `python3 rts_lole.py`: hourly LOLE (9.394 h/yr) and daily LOLE (1.369 days/yr) of RTS-79, used in Section IV-A and Table II.

# Which script makes which figure and table

1- Fig. 1 (framework diagram) is drawn in LaTeX, so no code makes it.

2- Fig. 2, change of LOLE and EENS against the conventional model: `run_main.py` then `make_figures.py`, which writes `fig_effect_sizes`.

3- Fig. 3, distribution of annual EENS: `run_main.py` then `make_figures.py`, which writes `fig_eens_ccdf`.

4- Fig. 4, optimizer convergence: `run_planning.py` then `make_figures.py`, which writes `fig_optimizers`.

5- Fig. 5, sensitivity: `run_sensitivity.py` then `make_figures.py`, which writes `fig_sensitivity`.

6- Table I, optimizer settings: `make_results_tables.py` (`T16_opt_settings.tex`).

7- Table II, model parameters: `make_results_tables.py` (`T01_parameters`). The values themselves are in `config.py`.

8- Table III, test systems: `make_tables.py` (`table1_systems`).

9- Table IV, adequacy indices, and Table V, paired changes: `run_main.py` then `make_tables.py` (`table3_main` and `table4_effects`).

10- Table VI, component classes, and Table VII, load points: `run_main.py` then `make_results_tables.py` (`T09_components` and `T10_loadpoints`).

11- Table VIII, optimizer comparison: `run_planning.py` then `make_tables.py` (`table5_optimizers`).

12- Table IX, sensitivity: `run_sensitivity.py` then `make_results_tables.py` (`T14_sensitivity`).

13- Table X, comparison with other methods: the three benchmark scripts then `make_comparison_table.py` (`tab_compare.csv`).

14- Table XI, simulated MTTF check: `check_mttf.py` then `summarize_mttf.py` (`mttf_summary.csv`).

15- Table XII, storage plans: `compare_plans.py` (`plans.csv`).

# Notes

1- The shared modules are `config.py` (all parameters and seeds), `data_sources.py` (RTS-79 data and the PGLib reader), `model.py` (stress index, hazard, calibration, sequential simulation, DC load-shedding LP and indices), `methods.py` (the comparison methods and the maximum-likelihood estimation of kappa and gamma), `planning.py` (storage planning objective) and `optimizers.py` (jDE, DE, PSO and GA).

2- The stress factors of the components are drawn once with a fixed seed, and the model variants share the same random numbers in each simulated year, so their differences are paired.

3- In the code, `stress_failure` and `stress_repair` are the two partial models of Table IV, and `TTF_EPS` is the offset epsilon of Eq. (9).

4- With this code, the 39- and 57-bus results of Table VIII reproduce exactly. On the 118-bus system the jDE results differ slightly (for example a best J of 186.02 instead of 186.23 M$/yr), most likely because of floating-point and process order. CPU times depend on the machine. The times in the paper were measured on two cores of an Intel Xeon at 2.10 GHz.

5- Some scripts also write extra outputs that the paper does not use, such as `T07`, `T08`, `T11`, `T12`, `T13`, `T15`, `T17`, `table6_planning`, `fig_mechanism`, `fig_planning` and `fig_benchmark`.
