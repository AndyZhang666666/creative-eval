# Creative Eval · First iteration

[中文](README.md) · [Project index](https://github.com/AndyZhang666666/AndyZhang666666/blob/main/PROJECTS.en.md) · [Review a saved score in Eval Lab](https://andyzhang666666.github.io/llm-output-eval/?sample=e06&dimension=structure&lang=en)

**Before scoring the story, how stable is the judge?**

This first iteration tests a rubric on [40 constructed examples](data/golden/). The author labeled 32 of them. [Saved outputs](results/) let you look for disagreement, variation across repeated scores and sensitivity to the order of a pair.

## What changed in the next version

[Eval Lab](https://github.com/AndyZhang666666/llm-output-eval) lets a reviewer inspect the quotation and keep a separate finding. It replays 18 saved outputs on six texts. A different, single-rater judge check uses 30 examples. These sets have different purposes and cannot establish a before-and-after improvement.

Saved model outputs and calibration results belong to their original samples and prompts. This documentation update does not rerun model evaluations or establish production accuracy. Labels and disagreements remain inspectable.

## Run locally

```sh
npm ci
npm run dev
```

The original model workflow requires your own authorised endpoint and credentials as described in `.env.example`. Evaluation, stability and agreement scripts may incur model costs. The current no-key review experience is [Eval Lab](https://andyzhang666666.github.io/llm-output-eval/).

## Documentation

- [Product scope](docs/PRD.md)
- [Design decisions](docs/DECISIONS.md)
- [Implementation details and original records, Chinese](README.md)

Use the repository’s existing licence and notices. This update does not change usage rights.
