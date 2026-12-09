# Arithmetic structure of the standard genetic code — explainer

A step-by-step explainer, for readers, of the preprint
"Arithmetic structure of the standard genetic code" by Ruslan Khafizov.

**Open the page:**
[ruslankhafizov.github.io/genetic-code-arithmetic-explainer](https://ruslankhafizov.github.io/genetic-code-arithmetic-explainer/)
(Russian version:
[add `?lang=ru`](https://ruslankhafizov.github.io/genetic-code-arithmetic-explainer/?lang=ru)).

The page follows the Results and Discussion sections of the preprint in
their order and summarizes the methods in its first chapters. The text of
each step is shown next to the code table and the panel of 33 codon
groups. On steps that show group sums, the page indicates which codons and
assignments enter the calculation.

The page opens in English; the RU button, or `?lang=ru` in the address,
switches it to Russian. It is a single self-contained file, `index.html`:
the texts, data, styles and program are inside, and no external libraries
are loaded, so a saved copy also works offline. On opening, the page
recomputes the group sums and the deterministic controls from copies of the
input datasets of release v2.2.12 of the main repository and checks them
against copies of the published CSV files; if any value disagrees, it shows
a warning. In Chapter 12, readers can rerun the Monte Carlo calculation of
`mc_significance.py` and `mc_sensitivity.py` and compare the resulting
counts with the published ones. The page uses the same pseudo-random number
generator and the same seed, so a full run reproduces them exactly. The
page also repeats the exact count over the classes of permutations among
blocks of equal size (`equal_size_permutations.py`). A full run also
reproduces the counts with repeated groups counted once; for the
correction for the choice of modulus, the page recomputes the values of
the standard code for every modulus from 2 to 200 and checks them against
the published table, whose corrected counts it shows.

The page is not part of the reproducibility pipeline and is not a source of
published numbers: the scripts and CSV files of the main repository remain
the authoritative definitions of all results.

## Related resources

- Preprint: [doi.org/10.5281/zenodo.20751290](https://doi.org/10.5281/zenodo.20751290)
- Manuscript sources, data and code:
  [github.com/RuslanKhafizov/genetic-code-arithmetic](https://github.com/RuslanKhafizov/genetic-code-arithmetic),
  archived at Zenodo under the concept DOI
  [10.5281/zenodo.20360037](https://doi.org/10.5281/zenodo.20360037)
- Interactive visualizer:
  [ruslankhafizov.github.io/genetic-code-arithmetic](https://ruslankhafizov.github.io/genetic-code-arithmetic/)

Up to release v2.2.8 the page was distributed with the main repository as
`explainer.html`; from release v2.2.9 it is published here.

## License

MIT License, copyright © 2025–2026 Ruslan Khafizov; see `LICENSE`.
