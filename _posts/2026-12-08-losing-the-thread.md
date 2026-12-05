---
layout: post
date: 2026-12-08
title: Losing the Thread
subtitle: Keeping track of runs while the design iterates
tags: [research software, reproducibility, data management, HPC, workflow design]
comments: true
permalink: /losing-the-thread/
---

One of my recent projects involved feature development with a clear goal, a fixed test for success and a planned release. I planned each phase in detail before it started. What changed, many times, was the design. It had to hold along several independent axes at once, and each new axis tested it. Related work moved in parallel, sometimes helping and sometimes conflicting. Each iteration had its own trial runs, and often its own datasets.

All of those runs wrote into one working folder on shared computing resources. My notes tracked the plan and the outcome of each iteration, but not which folder came from which iteration, commit or config. When I cleaned it up, the only way to tell what could go was to open each folder and read its logs.

Here I compare the classic development cycle with the iteration loop, trace each kind of drift to a step the runs skipped, and describe the naming and layout I use now.

# The classic cycle

Software engineering has a standard answer to "what is this, and can I rely on it?": spec, design, build, test, release. Each stage leaves a record: the spec says what is wanted, the design doc says how, commits and reviews say what changed, and tests say it works.

The cycle loops: a failed test sends a fix back to the code, and sometimes back to the design. The records stay true because tests in the repo check every change and are versioned with the code. The release matters most: it names the product after the outcome is known, fixes the commit, and gives the product a home others read from.

![Two rows. The classic cycle runs spec, design, build, test, release, each with its record, and failed tests loop back to the build or the design. The design iterations run goal and spec, design, build and run, measure, and back to design; each step leaves files behind (trial code in worktrees, scripts, run folders, parameters, datasets, metric tables) that the notes do not link back, and the release comes only at the end, for the code](../assets/img/post_imgs/records_fig1_cycle.png)

# Where the thread breaks

My work looped too, mostly at the design. The difference was the evidence: I measured each turn on datasets, not with a test suite. Several iterations were alive at once, and many landed in the code before the feature was ready.

Each iteration also left files behind: trial code in a git worktree, one-off scripts, run and parameter folders, metric tables, and sometimes a new dataset. The classic records still exist, in a different form:

- **Intent** (spec and design): mostly fixed, with dated changes. My planning tool covered this.
- **Trial history** (commits and reviews): what each iteration tried and what landed. Commits covered the code that landed; my notes covered the outcome.
- **Provenance**: where each output came from, meaning its commit, config, data and location. Nothing covered this; the folder name was the only link back.

The release at the end covers the code, not the runs that shaped it. Nothing in the loop marks when other work starts to depend on an output, so nothing renames it, fixes its version or moves it.

# The cleanup as a test

I cleaned up the working folder and treated it as a test of my notes. Every entry went through the same steps:

![The cleanup steps: inventory, monthly batches, a reference search, then one of four labels, each with its own action](../assets/img/post_imgs/records_fig2_cleanup.png)

The first inventory stalled for hours on one folder with millions of files, so I added a time limit per entry. Two rules made the rest manageable.

**Spend effort by size, not by count.** In the oldest batch, 88 of 97 entries were loose scripts and logs, under 10 MB in total, while one folder held 328 GB. The small files went into topic bundles with a manifest, and my time went to the few large folders.

**Keep the recipe, drop the outputs.** Outputs from code that has since changed cannot be reused. They can go when the script that made them is kept, no doc cites them as a result, and another copy exists or they are no longer needed. For 75 finished scratch folders, the scripts, configs, logs and small tables came to about 5 GB out of 558 GB.

This is the folder before and after the cleanup, leaving out runs started during it:

![Two bar charts, before and after the cleanup. Top-level entries fell from 388 to 94, and the size from 3.24 TB to 0.95 TB](../assets/img/post_imgs/records_fig3_before_after.png)

# What drifted

By drift I mean a note, name or path that was right when it was written and later became wrong without being changed. Each kind I found traces back to a classic step the runs skipped.

| What drifted | Example | Classic step the runs skipped | What catches it now |
|---|---|---|---|
| Names | "fresh", true for one week | A release is named after the outcome is known | Names hold only facts fixed at the start |
| Location | Live inputs inside an old run | A release moves a product to its shipped home | The first reuse moves an output to its own dataset |
| Code | A commit named in the notes that is on no remote | A tag fixes the commit on the remote | The reuse test below |
| Status | An old baseline retired while newer work still used it | A deprecation lists what depends on it | Status is a field in the run folder, set by hand |
| Scope | A folder read by scripts in three repositories | Interfaces are declared up front | The reference search covers every repository that reads the folder |
| Docs | A newer notes tree that a survey missed | The spec has one home | One conventions file, and a checklist that updates every doc citing a moved path |

None of these looked wrong on its own. A run named "fresh" was fresh for one week, and "v6" looked like a design version but was a prefix for generated data. A folder that looked like a side output was the environment that scripts in three repositories load before they run. The first batch deleted it because the reference search covered only one repository, and I restored it from its bundle. A single-user folder drifts like a shared one, only more slowly.

# Other ways to keep track

Would a good lab notebook have avoided this? Science has several ways to keep track of experiments, and each covers part of the gap:

| Method | What it tracks well | Where it fell short |
|---|---|---|
| Electronic lab notebook | Intent, decisions and outcomes, in time order | Written by hand after the fact, the same gap as my notes |
| Computational notebook, such as Jupyter | Code, output and text for one analysis | One analysis in one session; this work spanned worktrees and long cluster jobs |
| Dated folders plus a notebook ([Noble 2009](https://doi.org/10.1371/journal.pcbi.1000424)) | One folder per day, with a log | Closest to what I had; a date says when, not which commit |
| Workflow managers, such as Snakemake or Nextflow | Steps, inputs and software for each pipeline run | Much of the trial work ran outside any pipeline |
| Experiment trackers, such as MLflow | The commit at run start, plus the parameters and metrics the code logs | Needs a wrapper for job ids, failed jobs, uncommitted changes and a shared store |
| Data versioning, such as DVC | Pipeline stages with their inputs, outputs and parameters | Wants the work recast as its own pipeline; a poor fit for batch job arrays and millions of files |
| Run capture for command-line work, such as Sumatra ([Davison 2012](https://doi.org/10.1109/MCSE.2012.41)) | Commit, parameters, inputs and outputs, captured when a run starts | Closest in intent, but it launches each run itself, so batch jobs, worktrees and a second machine need extra work |
{: .even-cols}

None of these fits batch jobs on a cluster out of the box, and I treated the runs as throwaway checks, so I never set one up. Anything a tool wrote, such as commits and job logs, held up, so a small helper should write the run manifest when each run starts.

# Putting the release step back

A release for every iteration would be too slow. Instead, I do the useful parts of a release at two points: when a run starts, and when an output is first reused.

At the start, the name holds the facts that decide reuse, above all the commit:

```
runs/<topic>-<short commit>[-<variant>][-dirty]
    fit-params-a9933d8
    simulate-1m-40abd0e-seed3
scratch/<YYYY-MM-DD>-<topic>
```

- **Facts fixed at the start, never opinions.** Topic, commit and the one parameter that varies. Never `final`, `fresh`, `latest` or `v2`.
- **`-dirty` means the working tree had uncommitted changes**, and the diff is saved with the run.
- **Scratch folders carry a date**, so cleanup can go by age.

At reuse, the commit in the name stands in for a release version:

![The reuse test from a run name: the commit must be on the remote, an ancestor of the current branch, and the diff to the code the output depends on must be empty](../assets/img/post_imgs/records_fig4_reuse.png)

The first check matters because squash merges and deleted branches leave commits that no branch points to.

The layout gives reused outputs and their manifests a fixed home:

```
<project root>/
  index.tsv              one row per run, appended
  runs/<run-id>/
    run.json             commit, dirty flag, config hash, inputs, job ids, status, outcome
    scripts/  logs/  out/
  data/<dataset-id>/
    dataset.json         generator parameters, seed, commit, environment lock
  scratch/<date>-<topic>/
  _archive/              bundles, their index, deletion and rename logs
```

Timing matters: in one checkout, I edited a patched file minutes after the run that used it started, and saved the patch later, so neither the saved patch nor the file on disk was what ran.

Rules I have to remember each time drift like everything else, so I keep them in the project itself:

- **A short conventions file** at the project root.
- **A helper that creates the run folder** and fills the manifest from git, with no manual tracking.
- **A cleanup checklist** that follows the steps above and ends by updating every doc that cites a moved or removed path.

# Where this would not work

All of this comes from cleaning up one single-user folder, so it may not carry over. It fits poorly in these cases:

| Situation | Why this setup is a poor fit | What fits better |
|---|---|---|
| A folder shared by a group | Labels and status need an owner, and a shared folder has none | An owner field per folder, and cleanup rules the group agrees on |
| Very large, flat folders | The filesystem pays per file, so every scan, check and delete is slow | Fewer, larger files, and checks that look only at directories |
| Runs that are cheap to repeat | Tracking where a result came from costs more than a rerun | Dated scratch, deleted by age |
| Analysis with existing methods | More than it needs while the methods do not change; once a step has variants, the set of variants that ran becomes something to track | Scripts and a short README next to the outputs, and a workflow manager once steps vary |
| Audited or regulated work | A status field set by hand is not an audit trail | A proper data management system |
{: .even-cols}

# Takeaways

These are the lessons I took away from the cleanup:

- Classic records stay true because tests and the release live with the code. Dataset runs have neither, and most drift traces back to that gap.
- Names hold only facts fixed at the start. Status is a field set by hand.
- Move an output into its own dataset the first time it is reused.
- A mention is not a dependency. Search everything that reads a folder.
- Let a tool write the run manifest, and keep the conventions in the project itself.

Every note here was right on the day it was written, for a reader who already knew the work. The next reader, a future me or a collaborator, will not.
