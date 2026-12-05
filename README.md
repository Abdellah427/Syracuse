# Syracuse (Collatz) flights in C, Bash and gnuplot

[![CI](https://github.com/Abdellah427/Syracuse/actions/workflows/ci.yml/badge.svg)](https://github.com/Abdellah427/Syracuse/actions/workflows/ci.yml)

For every starting value U0 in an interval, a C program computes the Syracuse
(Collatz) sequence; a Bash script drives the runs, then plots and summarises
the results with gnuplot and ImageMagick:

- **maximum altitude** reached by each sequence,
- **flight time** (steps until 1),
- **time in altitude** (steps spent above U0),
- **every sequence Un** overlaid on one chart,
- a summary file with the average, minimum and maximum of each measure.

School project, CY Tech, 2023, by Abdellah Hassani and Thibault Garcia-Megevand
(report: [`Rapport PROJET SYRACUS.pdf`](Rapport%20PROJET%20SYRACUS.pdf)).

![Results for U0 between 100 and 500](example-100-500/Merged_result.jpeg)

## Try it

Needs `gcc`, `gnuplot` and ImageMagick (`sudo apt install gcc gnuplot-nox imagemagick` on Debian / Ubuntu / WSL):

```bash
git clone https://github.com/Abdellah427/Syracuse.git
cd Syracuse
./syracuse.bash 1 200      # charts and summary land in results/
./syracuse.bash -h         # help
```

The script asks before replacing an existing `results/` folder. Every push
runs it in [GitHub Actions](https://github.com/Abdellah427/Syracuse/actions/workflows/ci.yml),
which keeps the generated charts as a downloadable artifact.

Summary for U0 in [100, 500] (`example-100-500/synthese-100-500.txt`):

| | average | min | max |
| --- | --- | --- | --- |
| maximum altitude | 4 277.1 | 100 | 39 364 |
| flight time | 57.4 | 7 | 143 |
| time in altitude | 17.2 | 0 | 67 |

## Files

| Path | Content |
| --- | --- |
| `syracuse.c` | Computes one sequence and writes it with its altitude, flight time and time in altitude |
| `syracuse.bash` | Runs every U0, plots with gnuplot, merges the charts, writes the summary |
| `example-100-500/` | A full run for U0 in [100, 500] |

Portfolio: [abdellah-hassani.fr](https://abdellah-hassani.fr/#catalogue)
