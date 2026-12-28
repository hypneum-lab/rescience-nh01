# Agent handoff for ReScience NH-01

Use this note to navigate the archived submission and its later material. It does not alter the frozen submission package.

## Version boundary

The submission package is frozen at the recorded 2026-10-31 tag and submitted at the repository issue linked in the README. Keep its code, claims, figures, and registered verdicts intact. The diagonal self-coupling ablation is later material in [version 2](https://github.com/hypneum-lab/rescience-nh01/pull/8), merged on 2026-11-08. It has its own registration and does not change the frozen package.

## Comparing the two diagonal conventions

At zero temperature and a dreaming time of 10, the original
[confirmatory run D2](../data/nh01_confirmatory/summary.json) reports
a ratio of 3.86 with a zero diagonal on seeds 0–9. To isolate the
convention, use both arms of [the D4 ablation](../data/nh01_diagonal_ablation/summary.json)
on seeds 200–209. The ratios are 3.90 with the diagonal zeroed and
1.90 with it retained. Each arm uses its own Hebbian baseline. The
[article](../article/article.md) gives the intervals and the distinction
between the registered question and the descriptive comparison.

## Reproduction and reporting

Start with the [data](../data/README.md), [registrations](../prereg/README.md), [code](../code/README.md), and the relevant frozen registration. Verify [the data manifest](../data/MANIFEST.sha256), the exact code/tag provenance, discrete cell outcomes, exclusions and generated summaries. On a new platform, distinguish exact discrete agreement from floating-point diagnostics and figure rendering. A passing test suite checks implementation behavior; it does not by itself reproduce the scientific grid.

When describing the correlated-pattern results, retain the recorded uncertainty at the most correlated condition and the grid-resolution caveat. Keep computational replication, same-host provenance rerun, independent reproduction, and post-freeze ablation as distinct labels. A methodological comparison from another Hypneum project cannot update NH-01's estimates or repair its frozen submission.

## Reading guide · 2026-12-28

```mermaid
flowchart TD
    A["D4 paired inputs"] --> B["Zero the diagonal in both kernels"]
    A --> C["Keep the diagonal in both kernels"]
    B --> D["Compare dream with zero-diagonal Hebb"]
    C --> E["Compare dream with full-diagonal Hebb"]
```

[Back to the README](../README.md) · [Logo (SVG)](assets/hypneum-logo.svg)
