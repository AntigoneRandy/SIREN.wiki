# Paper Updates

**Towards Reliable Verification of Unauthorized Data Usage in Personalized Text-to-Image Diffusion Models**  
*IEEE S&P 2025 · [arXiv:2410.10437](https://arxiv.org/abs/2410.10437)*

*Updated December 2026*

Following a self-review of the published paper, we updated the arXiv version ([arXiv:2410.10437](https://arxiv.org/abs/2410.10437)) to correct two plotting errors and minor textual issues. The main conclusions of the paper remain unaffected.

### 1. Figure 7(d) and Section 5.4 (CelebA-HQ, α = 10⁻⁹)

In the published plot, the SIREN entry at the 5% coating ratio (TPR = 0%) was omitted during plotting, shifting the subsequent points by one position. The corrected values are:

| Ratio of coated images | 5%   | 10%   | 20%   | 30%   | 40%   | 50%–100% |
| ---------------------- | ---- | ----- | ----- | ----- | ----- | -------- |
| Published TPR (%)      | 1.65 | 93.17 | 94.12 | 99.72 | 100   | 100      |
| Corrected TPR (%)      | 0    | 1.65  | 93.17 | 94.12 | 99.72 | 100      |

Accordingly, the corresponding sentence in Section 5.4 has been updated to:

> "SIREN achieves a TPR of >90% at α = 10⁻⁹ when the ratio of coated images exceeds 20%"

SIREN still outperforms DIAGNOSIS in this setting, and the findings in Section 5.4 remain unchanged.

### 2. Figure 11 (Meta-learning)

The "w/ meta learning" curves in Figure 11 have been replotted from the original training logs. In the published version, panel (a) used an earlier run trained without the DM loss, and panel (b) included an outdated layout draft instead of the final run. The original TensorBoard logs are available here:
- [`events.out.tfevents.1716441495`](https://raw.githubusercontent.com/wiki/AntigoneRandy/SIREN/logs/events.out.tfevents.1716441495)
- [`events.out.tfevents.1716829794`](https://raw.githubusercontent.com/wiki/AntigoneRandy/SIREN/logs/events.out.tfevents.1716829794)

With the corrected curves, meta-learning still starts from a lower loss and converges faster, and the conclusions of this section are unaffected.

### 3. Minor Edits

Fixed minor typos and refined wording in several places for clarity.

---

We apologize for any inconvenience or confusion these errors may have caused. For questions, please contact the corresponding authors.

SIREN Authors
