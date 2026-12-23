# ModStyle: Noise-Conditioned Modulation Fields for Single-Reference Stylization in MM-DiTs

Official repository for **ModStyle: Noise-Conditioned Modulation Fields for Single-Reference Stylization in MM-DiTs**.

> **Status:** This paper is currently under review. The full training code, inference scripts, and pretrained checkpoints will be released upon acceptance.

![Teaser](assets/teaser.jpg)

## Overview

ModStyle adapts a frozen Multimodal Diffusion Transformer (MM-DiT) to a single style reference image.
It keeps all backbone weights frozen and needs no reference branch at inference.

![Method Overview](assets/pipeline.png)

Key ideas:
- **Noise-conditioned AdaLN modulation field:** Learns shared offsets and per-block residuals across five noise knots.
- **Content-token protection:** Active prompt words keep the base modulation, while style enters only through `<pad>` and image tokens.
- **Late-block Cayley rotation:** Applies a rank-4 norm-preserving orthogonal channel rotation to late image activations before AdaLN.
- **Two-stage training:** Anchors the global medium at high noise, then refines local brushwork with shallow matched-noise distribution alignment.

## Qualitative Results

### Comparison with Baselines

![Qualitative Comparisons](assets/qualitative.jpg)

### Continuous Style Strength Control

Scaling the learned offsets and Cayley generators by a single scalar $s \ge 0$ smoothly adjusts stylization intensity at inference without retraining.

![Style Strength Control](assets/strength_control.jpg)

## Release Plan

- [ ] Modular FLUX.1-dev training and inference code
- [ ] Pretrained style checkpoints
- [ ] Evaluation scripts

## License

This repository is released under the [MIT License](LICENSE).

## Citation

```bibtex
@article{modstyle2026,
  title   = {ModStyle: Noise-Conditioned Modulation Fields for Single-Reference Stylization in MM-DiTs},
  author  = {Anonymous Authors},
  journal = {IEEE Transactions on Multimedia},
  year    = {2026}
}
```
