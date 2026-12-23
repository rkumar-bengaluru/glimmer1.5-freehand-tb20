# Muse Glimmer 1.5 + FreeHand on Terminal-Bench 2.0

Meta's open model **Muse Glimmer 1.5**, run as a coding agent in **[FreeHand](https://pypi.org/project/freehand-ai/)**
0.1.5, on 10 random **Terminal-Bench 2.0** tasks through **OpenRouter** (DeepInfra pinned, no fallbacks), with
[Harbor](https://pypi.org/project/harbor/) 0.28.0 running each task in its own container.

**Status:** set up, no run yet. The first run, seed 20261223 (`runs/2026-12-23-seed-20261223/tasks.txt`: 6 medium,
4 hard), is waiting for OpenRouter credit.

## Run it

```
uv tool install harbor==0.28.0
setup/get-tasks.sh                                            # the 89 tasks, into ~/.harbor-data/terminal-bench
setup/build-freehand.sh                                       # FreeHand once, for the task containers
cp .env.example .env                                          # then put your OPENROUTER_KEY in it
./run.sh runs/try fix-git                                     # one task
mkdir -p runs/seed-42
python3 scripts/pick.py 42 > runs/seed-42/tasks.txt           # 10 random tasks, reproducible from the seed
./run.sh runs/seed-42 --from runs/seed-42/tasks.txt
python3 scripts/report.py runs/seed-42                        # the results as a Markdown table
python3 scripts/scrub.py runs/seed-42                         # remove your key before you commit a run
```

## The settings

`config/freehand-glimmer.json`: model `meta/muse-glimmer-1.5`, DeepInfra pinned with no fallbacks, reasoning effort
high, temperature 1.0, top-p 0.95, top-k 64 (Meta's recommended sampling), 64K context, 8,192 tokens per reply. Each
task keeps Terminal-Bench's own time limit. Pinned versions are in `versions.env`.

## Files

```
run.sh                       run tasks with FreeHand + Glimmer on OpenRouter
agents/freehand_agent.py     FreeHand as a Harbor agent
config/freehand-glimmer.json the model, the provider and every setting
versions.env                 pinned versions
setup/get-tasks.sh           download Terminal-Bench 2.0
setup/build-freehand.sh      build FreeHand once, for the task containers
scripts/pick.py              draw N random tasks from a seed
scripts/report.py            a run's results as Markdown
scripts/scrub.py             remove the key from a run before committing it
runs/                        the runs, each with its tasks and Result.md
```
