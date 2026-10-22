# abc-model

Activity-by-Contact (ABC) model of enhancer-gene regulation, as a fast Python package.

ABC scores each candidate element E for each gene G within 5 Mb:

```
ABC(E, G) = Activity(E) × Contact(E, G) / Σ_e Activity(e) × Contact(e, G)
```

Results match the legacy [ABC pipeline](https://github.com/broadinstitute/ABC-Enhancer-Gene-Prediction);
the documentation lists the bugs fixed along the way.

## Install

```bash
pip install abc-model            # add [hic] for .hic files, [sc] for single-cell helpers
```

## Use

Command line, with the legacy config and biosample table:

```bash
abc-model run --config config.yaml
```

Python:

```python
import abcmodel as abc

pred = abc.predict.run(elements, genes, accessibility="DHS")
pred = abc.sc.predict_groups("fragments.tsv.gz", adata.obs["leiden"])  # scATAC-seq
```

See the [documentation](https://abc-model.readthedocs.io) for the full API, single-cell usage and methods.

## Development

```bash
pixi install && pixi run pre-commit install
pixi run test && pixi run lint && pixi run docs
```

## Citation

Fulco CP *et al.* Activity-by-contact model of enhancer–promoter regulation from thousands of CRISPR perturbations. *Nat. Genet.* 51, 1664–1669 (2019). See `CITATION.cff`.
