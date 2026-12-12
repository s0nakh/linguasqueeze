# Hy-MT3-7B in small GGUF formats: which one to pick for Kazakh / Russian / English translation

Model: [tencent/Hy-MT3-7B](https://huggingface.co/tencent/Hy-MT3-7B). Files made with llama.cpp (`llama-quantize`) from the
Q8_0 conversion; our Q8_0 matches the official one to within 32 bytes in size and in the three tensor hashes we checked.
Test: 300 FLORES-200 devtest sentences not used in the first round, five directions (en→kk, kk→en, en→ru, ru→en, kk→ru),
greedy decoding, chrF, one Kaggle T4. Rules R1–R3 were written down before the run; paired bootstrap, 95% interval.

| File | Size | chrF (mean of 5 directions) | tokens/s (T4) |
|---|---|---|---|
| Official Q4_K_M | 5.15 GB | 58.13 | 36.9 |
| **IQ4_XS, no imatrix** | **4.20 GB** | 58.06 | 45.8 |
| IQ4_XS, imatrix from kk+ru Wikipedia | 4.17 GB | 58.15 | 45.9 |
| Official IQ2 | 3.87 GB | 57.48 | 31.6 |
| Q3_K_M, imatrix from kk+ru Wikipedia | 3.79 GB | 58.01 | 37.8 |
| Q3_K_M, no imatrix | 3.79 GB | 57.98 | 37.9 |

Paired differences (chrF, 95% CI):

- **IQ4_XS vs official Q4_K_M: +0.02 [−0.16, +0.21]** on the 300 new sentences, −0.03 [−0.17, +0.12] on all 500 (new + first round). No loss seen; the file is 19% smaller (4.17 GB with imatrix) and generates ~24% faster. Rule R1 (lower bound ≥ −0.5, size ≤ 0.90×): confirmed.
- **Q3_K_M vs official IQ2: +0.53 [+0.24, +0.80]** (500 sentences: +0.49 [+0.27, +0.71]; Kazakh directions +0.50 [+0.13, +0.86]), at 2% smaller size. Rule R2: confirmed.
- **imatrix on or off:** IQ4_XS +0.09 [−0.08, +0.25], Q3_K_M +0.04 [−0.17, +0.26] (with minus without). Rule R3: not needed. Kazakh directions alone for IQ4_XS: +0.24 [+0.02, +0.47], on the edge.
- No looping or wrong-language outputs beyond the official Q4_K_M (rule R4).

So: a plain `llama-quantize … IQ4_XS` (no calibration text needed) gives official-Q4_K_M quality in a 4.2 GB file for these three languages.

Limits: one model, one test set (FLORES), one metric (chrF), no human raters, greedy decoding (the authors recommend temperature 0.7),
speed from a single T4 run. Calibration language itself did not matter in the first round (200 sentences): see `experiments/calibration-language/`.

`summary.json` has the numbers above. FLORES-200 (CC BY-SA 4.0), NLLB Team et al., 2022: https://github.com/facebookresearch/flores
