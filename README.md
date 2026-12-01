# Heuristic tournament for multi-line production scheduling

Research code and results for the article *A Training-Free Heuristic Tournament for Interactive, Dynamic Scheduling of Multi-Line Food Production* by Karen Tasmania Malu Talo, Nikhil Lal, Vaibhavi Kapadia and Sachinandan Sen (The University of the South Pacific). If you use this code, please cite the article.

This folder reproduces every number in Sections VI–VII of the article. It contains no company data: all instances are generated from fixed random seeds.

## Files

| File | What it does |
|---|---|
| `engine.py` | Research version of the scheduling engine: the seven ranking rules, greedy list scheduling (Algorithm 1), the weekly-service check with one crew, the five criteria, and the normalised score with the system's rounding and tie-breaking |
| `generate.py` | Synthetic instance generator (Table 4) |
| `exact.py` | Exhaustive search for the optimal weighted tardiness on small instances (RQ3) |
| `dynamic.py` | Repair policies: fit-in insertion, fit-in reallocation, full rebuild (RQ4) |
| `run_experiments.py` | Runs the experiments and writes raw results to `results/` |
| `analyze.py`, `analyze_paired.py`, `analyze_weights.py` | Summaries, statistical tests, paired comparisons, weight sensitivity |
| `make_tables.py`, `make_figure_wins.py` | Table rows and Figure 5 used in the article |
| `moser.py`, `run_moser.py`, `time_moser.py`, `analyze_moser.py`, `compare_published.py` | Reader, runs, summary and comparison with the published best solutions for the real-life instances of Moser et al. (Table 9) |
| `results/` | Raw and summarised results from the runs reported in the article |

## Running it

Needs Python 3.10 or later with `numpy`, `scipy` and `matplotlib`.

```
python run_experiments.py all      # static, timing, exact, dynamic (about 3 minutes on 2 cores)
python run_experiments.py ties     # tie-breaking check
python analyze.py                  # writes results/summary.json and single_best_rule.json
python analyze_paired.py           # writes results/paired.json
python analyze_weights.py          # writes results/weights.json
python make_tables.py              # writes results/tables/*.tex
python make_figure_wins.py         # writes ../figures/fig_wins.pdf (create that folder first)
```

Run times depend on the machine; every other result is deterministic.

## Differences from the deployed system

The research engine follows the system's code for the rules, placement, maintenance check and scoring. Unlike the deployed system, it works in minutes on a continuous calendar rather than on calendar dates and shift windows, does not model the overtime window, and stores nothing in a database. For public benchmark instances it also accepts line-dependent processing times (a list per line in `Job.p`), order-level eligibility (`Job.lines`), line-dependent setup matrices (`Instance.setup_by_line`) and a starting state per line. A line's choice is cached and recomputed only when that line was used or its chosen job was taken, which gives exactly the same schedules as recomputing every step.

## Public benchmark instances

Download `real-life.zip` from the instances of Moser et al. (2022), https://doi.org/10.5281/zenodo.4118241, unzip it, and run:

```
python run_moser.py path/to/real-life      # writes results/moser.json
python time_moser.py path/to/real-life     # single-process run times, results/moser_timing.json
python analyze_moser.py                    # writes results/moser_summary.json
python compare_published.py path/to/real-life.xlsx   # best published runs, results/moser_published.json (needs openpyxl)
python make_tables.py                      # also writes results/tables/moser.tex
```

`real-life.xlsx` comes from the authors' results record, https://doi.org/10.5281/zenodo.4284100; its sheet `Tardiness - Makespan` lists every simulated-annealing run, and the comparison takes the best run per instance.

`moser.py` reads the instance files. Times stay in seconds; each material becomes a product; the per-machine setup matrices (index 0 is the dummy job: initial setups and clearing times) become `Instance.setup_by_line`; machines with a processing time of -1 are not eligible; orders without a due date are never late; every order has weight 1. The instance files are not included here: download them from Zenodo.
