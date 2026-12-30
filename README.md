# PU learning on sanctioned suppliers' contracts

When sanction records go missing for some suppliers more than others, which public contracts stop looking suspicious?

I hid half of the known sanction links in 2.3 million Mexican procurement records, either at random or mostly for one kind of supplier, and compared three ways of learning from positive and unlabelled data: logistic regression, PU bagging and SAR-EM.

**A better score can hide a worse shortlist.** When the hidden links belonged mostly to suppliers paid through direct awards, all three models found more linked contracts in the top 5%. With each supplier capped at 22 test records, they reached far fewer of those same suppliers:

| | Record recall, full test | Direct-award suppliers reached, capped test |
| --- | ---: | ---: |
| Logistic regression | 15.18% → 19.10% | 18.55 → 9.53 |
| PU bagging | 10.32% → 12.66% | 17.66 → 11.67 |
| SAR-EM | 20.14% → 20.70% | 19.20 → 8.76 |

<sub>Random hiding → direct-award hiding, means over three seeds.</sub>

A supplier's sanction does not prove wrongdoing in any particular contract, and the hiding here is simulated. It does not describe how sanctions are really reported in Mexico.

## Files

**Data:** `contracts_allfeatures.feather` from [Medina-Hernández et al. (2026)](https://github.com/mmedina-hdez/detecting_corruption_mexico/blob/main/data.txt).

**Code and results:** Open [COMP0173_2.ipynb](COMP0173_2.ipynb). Figures 1–2 appear inline. **Paper tables** shows Tables 1–5.

- [paper.pdf](paper.pdf) — the full paper
- [main.csv](main.csv) — record recall and supplier coverage
- [paired.csv](paired.csv) — selective vs. random hiding by model and seed

**Credits:** Supplier sampling follows [Medina-Hernández et al.](https://doi.org/10.1038/s41598-026-48873-w). Implemented grouped SAR-EM following [Bekker et al.](https://doi.org/10.1007/978-3-030-46147-8_5) and used Roy Wright’s `BaggingPuClassifier` from [pulearn](https://pypi.org/project/pulearn/0.2.0/) unchanged.

Individual coursework for COMP0173, MSc Artificial Intelligence for Sustainable Development, UCL, 2026. The paper states how generative AI was used.
