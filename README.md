# Clinical Associations of Cognitive Performance in People with Late-Onset Unexplained Epilepsy

Data and code accompanying Guazzo et al., *Clinical Associations of Cognitive Performance in People
with Late-Onset Unexplained Epilepsy*.

**Published dataset (data + code, with DOI):** https://bdsp.io/content/0tfnpb0q72g5wtq0tqhy/1.0.0/

## Contents

| File | Description |
|---|---|
| `association_analysis.ipynb` | Linear-regression association analysis → **Figure 1** |
| `prediction_analysis.ipynb` | Random-forest feature selection + three logistic-regression models for early-MCI classification → **Figures 2–4** |
| `Figure1.pdf` … `Figure4.pdf` | Figures produced by the notebooks |

## Data access

The de-identified harmonized dataset (`data.csv`, 192 participants × 51 columns) is **not** included in
this repository. It is governed by the BDSP Credentialed Health Data Use Agreement and is distributed
through the Brain Data Science Platform. After credentialed access is granted and the data use agreement
is signed, download it with:

```bash
aws s3 sync s3://bdsp-opendata-credentialed/clinical-associations-loue/ ./clinical-associations-loue/
```

See the published project page above for the access application.

## Reproducing the results

The analysis runs on CPU in minutes (no GPU required):

```bash
pip install pandas numpy scipy scikit-learn statsmodels matplotlib jupyter
jupyter nbconvert --to notebook --execute association_analysis.ipynb
jupyter nbconvert --to notebook --execute prediction_analysis.ipynb
```

The notebooks expect `data.csv` in the working directory.

## Credits

- **Alessandro Guazzo** — Lead developer and repository maintainer
- **Yicheng Zhang** — Data manager and code reviewer
- **Alice D. Lam** — Project supervisor

## License

Code is released under the GNU General Public License v3.0 (see `LICENSE`). The dataset is governed
separately by the BDSP Credentialed Health Data Use Agreement.
