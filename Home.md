This wiki accompanies the paper

> Somayeh Hussaini, Tobias Fischer and Michael Milford, **Automatic Map Density Selection for Locally-Performant
> Visual Place Recognition**, arXiv:2602.21473, 2026. [[arXiv]](https://arxiv.org/abs/2602.21473)

The paper selects how densely a visual place recognition (VPR) map is stored, so that a target Local Recall@1 is met
in a target fraction of the route segments.

## Pages

- [Supplementary Material](Supplementary-Material) has five parts:
  - results at low targets;
  - the lookup and learned-predictor Local Recall@1 estimators compared;
  - ablations of the predictor;
  - view-change and uniform-distance reference sampling compared;
  - maps of the references our selectors keep.

## Code

The code is in the main repository. The [README](../blob/main/README.md) explains how to reproduce Figure 3 and Table I
of the paper.

## Citation

```bibtex
@article{hussaini2026automatic,
  title={Automatic Map Density Selection for Locally-Performant Visual Place Recognition},
  author={Hussaini, Somayeh and Fischer, Tobias and Milford, Michael},
  journal={arXiv preprint arXiv:2602.21473},
  year={2026}
}
```
