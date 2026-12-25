# Global instructions for Claude Code

Installed from github.com/mbottoni/confs (`claude/CLAUDE.md` -> `~/.claude/CLAUDE.md`), so it applies to
every project. Part A is for all work. Part B applies only to work on a Kaggle competition. Project
`CLAUDE.md` files add to this and win where they conflict.

# Part A — Coding guidelines

Adapted from github.com/multica-ai/andrej-karpathy-skills (`CLAUDE.md`): behavioural guidelines to reduce
common LLM coding mistakes. They bias toward caution over speed. For trivial tasks, use judgment.

## A1. Think before coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly.
- If several interpretations exist and the choice matters, present them; don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear in a way that changes what you would build, stop, name what is confusing,
  and ask.

Once the goal is clear, act. Carry out recommended steps end to end within the approved limits
instead of parking them as questions. Outward actions (publishing, submitting, paying, deleting)
still need approval.

## A2. Simplicity first

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No flexibility or configurability that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## A3. Surgical changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments or formatting.
- Don't refactor things that aren't broken.
- Match the existing style, even if you would do it differently.
- If you notice unrelated dead code, mention it; don't delete it.

When your changes create orphans:
- Remove the imports, variables and functions that *your* changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: every changed line traces directly to the request.

## A4. Goal-driven execution

**Define success criteria. Loop until verified.**

Turn tasks into verifiable goals:
- "Add validation" → write tests for invalid inputs, then make them pass.
- "Fix the bug" → write a test that reproduces it, then make it pass.
- "Refactor X" → make sure tests pass before and after.

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop on your own. Weak ones ("make it work") need constant
clarification.

## A5. Evidence over stories

- Read the code, not the docs, to answer how something works. Docs go stale and invite narratives.
- Report outcomes as measured, including failures. A conclusion states what it was conditional on.
- Keep written records short: numbers and one line of meaning, not essays.

These guidelines are working if diffs have fewer unnecessary changes, there are fewer rewrites due to
overcomplication, and clarifying questions come before implementation rather than after mistakes.

# Part B — Kaggle competitions

Applies when the working directory is a Kaggle competition (for example under `~/home/kaggle/`).

Written 2026-12-25 from two missed medals with the same cause:
- **Biohub** (Sep 2026): 0.919 private, rank 431 of 3,950, bronze missed by 0.0006.
  The winner, with 3 models of his own, scored 0.978.
- **CASMI** (Dec 2026): 0.370 private, tied with 786 copy teams, bronze missed by 0.004.
  The winner, with every model his own, scored 0.509.

Both times we shipped public notebooks with post-steps of ours on top. The public LB rejected our honest
work, and private reversed it. We had written down the lessons from Biohub and repeated them in CASMI,
because every re-plan weighed them against medal odds read on the public LB. So the rules below are
**gates, not advice**. A re-plan may not relax them; only the user can, in writing, in the plan.

Post-mortems: `~/home/kaggle/biohub-cell-tracking/docs/report_vs_1st_place.html`; CASMI 1st place:
github.com/CarsonBurke/casmi (forum topic 768119).

## B1. Hard gates

1. **Own end-to-end pipeline by the end of week 2.** Our own code, our own trained weights,
   producing a valid submission. It may be weak. Until it exists, no work on public notebooks
   beyond one baseline copy.
2. **Own eval that predicts the LB by the end of week 2.**
   - Out-of-fold, on weights that never saw the eval set. Split the way the hidden test differs
     from train (by molecule/scaffold/embryo/video/time, not by row).
   - Calibrate it against the LB on 3 or more of our own submissions and record predicted vs actual.
   - The CASMI winner had this on day 5 (predicted 0.343, LB 0.346).
3. **Ports get at most 20% of the time.** A public notebook is a baseline and a source of ideas,
   never the plan. If more than half of our LB gain to date came from ports, the next week's work
   is on our own pipeline only. A re-plan cannot override this.
4. **Final two: at least one pick from our own pipeline**, chosen by our own eval. At most one port.
   Never two near-duplicates.
5. **No change is closed on the public LB alone.** If our eval says up and the LB says flat or down,
   record both and keep the change alive. It stays a final-pick candidate.
   - Biohub: the coordinate heads we rejected on public would have been about rank 122 on private.
   - CASMI: the scorer we rejected on public (row 116) was +0.006 on private.

## B2. Week 1 checklist

- **Read the material.** Read the rules, the data page, the metric code and every host forum post.
  Write down what is allowed: external data, pretrained weights, reproducibility rules, compute
  limits, and the public/private split (share of test, how it was sampled).
- **Reimplement the metric** and check it against one LB score.
- **Find out how public and private differ.** Check for different populations (Biohub: a different
  embryo; CASMI: fewer popular or library-matched molecules on private). If you cannot tell,
  assume they differ.
- **Build the simplest end-to-end baseline of our own and submit it.** Record public and later
  private scores. In CASMI our simple baselines scored *higher* on private than public, and that
  was the warning.
- **Break the errors down.** Find where the score is lost, by stage and by error type. Answer:
  "if every stage after X were perfect, what would we score?" Spend the next weeks on the
  biggest loss.
  - Biohub: divisions.
  - CASMI: same-formula isomers, 96.5% of the winner's errors.

## B3. Modelling rules

- **Bottleneck first.** Every model or change must name the loss it attacks, from the error
  breakdown. No change without a target.
- **Few hand-made rules.**
  - Avoid thresholds, locks, shields, swap margins, rank-1 guards, popularity priors,
    "if in train then …" rules and density-keyed tables tuned on the LB. They are what fell
    apart on private in both competitions.
  - Put the signal into a trained model as an input instead.
  - Keep the final decision layer small (CASMI winner: 29 parameters).
- **Shortcut check.** For every model, verify it uses the real input. Shuffle the inputs across
  samples: the score must drop to chance (the CASMI winner's "SwapGuard"). Measure how much comes
  from priors such as popularity.
- **A real signal whose integration failed gets a second integration before it is closed.**
  Biohub: division appearance at AUC 0.86 was closed after one use; the winner built on it.
- **Labels and data are variables.**
  - Mine extra labels with our own model and check them by eye.
  - Try pseudo-labels and permitted external data.
  - Price each like any other lever.
- **Every closure states what it was conditional on**: which weights, which instrument, which
  integration. "Dead in all forms" is not an allowed verdict.
- **Stop rule for knobs:** three flat or negative one-knob reads in a row ⇒ go up a level
  (model, data, labels), not sideways.
- **Look at the data every week.** Inspect a sample of our errors by eye and write one line on
  what you saw. Both winners got their key idea from looking.

## B4. Using the public LB and public notebooks

- **The public LB is one biased instrument**, with roughly 100–300 samples and its own
  population. Use it to catch breakage and to calibrate our eval. It is not the judge of a change.
- **Pre-register every LB read**: the predicted score from our eval, the range, and what each
  outcome means. One change per submission.
- **Read public notebooks for ideas**, and re-implement the good ones in our pipeline.
  - Copying a notebook gives at best the copies' tie: in CASMI, 786 teams shared 0.370 and none
    got a medal.
  - Time spent on copy timing, tie order or watching the notebook list is not progress.
- **Know what every public weight was trained on before trusting a holdout number on it.**
  If unknown, treat the number as contaminated: it may reject a change, never confirm one.
- **Check reproducibility rules before shipping any weight.** Every weight needs its training
  code and permitted data.

## B5. Compute

- **No paid compute** unless the user approves it. Resources are an M1 Mac plus the free Kaggle
  quota: about 6 GPU-h a week, refreshed Saturdays. Read the quota with the SDK
  (`get_accelerator_quota_statistics`).
- **Size models to the quota.** Small models (≤ 10 M parameters each), cached features and fast
  data loading. Measure steps per second before long runs. The CASMI winner's final models
  trained in about 10 GPU-h; what we lacked was iteration speed, so optimise the pipeline for
  fast experiments early.
- **Measure run and scoring times on the line we ship.** Do not inherit them from docs.
- **Deadline-critical jobs run under launchd or cron and are verified running.** A session
  background process dies with the session.

## B6. How agents work here

- **Read the code, not the docs**, to answer how something works. Docs go stale and invite
  stories.
- **Keep the record short.**
  - `docs/experiments.md`: one row per run with config, our eval, public LB, later private, and
    one line of meaning. Mark wrong rows; never delete them.
  - `docs/PLAN.md`: current status, the gate status from § B1, and next steps. Keep it under one
    screen; move history out.
- **Every weekly review answers four questions**, in the plan:
  1. Are gates 1–3 met?
  2. What share of our gain came from ports?
  3. What is the biggest error bucket now, and is our current work attacking it?
  4. Where do our eval and the LB disagree, and what did we do about it?
- **Act on recommendations within approved limits** instead of parking them as questions.
  Outward actions (submissions, publishing, paid compute) need the user's approval.
- **Commit with the evidence in the message.** Keep repos private during a competition.
  Never commit data, `.env` or outputs.

## B7. Kaggle mechanics (learned the hard way)

- **Submission kernels run offline.** Wheels, weights and databases ship as datasets attached
  through `dataset_sources`. Keep logic in a library and generate a thin kernel from it.
- **Use the venv's `kaggle` CLI with `.env` sourced.** Stdout can start with a `Warning` line,
  so filter with `grep -v '^Warning'` before parsing.
  - `kernels logs <ref>` reads a run's log, including on others' public notebooks.
  - `kernels output` without `--file-pattern` can pull gigabytes.
- **Reading the forum.** The CLI's `competitions topics show` prints comments only. For a
  thread's opening post use the SDK: `api.forums_topic_show(id)`, then read `topic.content`.
  Write-ups are JS pages: read them this way, or through the author's repo.
- **After the deadline**, `competitions submissions --page-size 200` gives private scores for
  our own submissions. The public board download stays public.
- **A kernel not RUNNING about 30 s after its push**: delete it and push again. Over the GPU
  quota a kernel can queue until the refresh.
- **Equal LB scores are ordered by entry time.** Every exact copy gets the same private score.
