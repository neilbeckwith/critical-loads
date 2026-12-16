# Critical Loads and Levels

**Live site:** [neilbeckwith.github.io/critical-loads](https://neilbeckwith.github.io/critical-loads/)

An interactive, single-page guide to critical loads and critical levels for air pollution effects on ecosystems, following the UNECE Convention on Long-range Transboundary Air Pollution (CLRTAP) Mapping Manual, Update 2024.

## What is in it

- Critical load vs. critical level, defined
- An interactive simple mass balance (SMB) calculator with sliders for base cation deposition and weathering, chloride deposition, net uptake, critical ANC leaching, nitrogen immobilization, uptake, denitrification fraction, acceptable nitrogen leaching, and sulphur and nitrogen deposition
- Outputs: CLmax(S), CLmin(N), CLmax(N), CLnut(N), piecewise acidity exceedance (Regions 0 to 5), and nutrient nitrogen exceedance, each tappable for an explanation
- A canvas chart of the critical load function with the deposition point, protected region, and CLnut(N); tap the chart to move the deposition point
- Empirical vs. modelled critical loads, with examples from Table 5.1 of the manual (Bobbink et al., 2022)
- Mapping workflow: receptors, gridding, EMEP deposition, percentiles
- Critical levels table for SO2, NOx, and NH3, plus ozone AOT40 vs. stomatal flux (POD)
- Dynamic models, target loads, and recovery delay (MAGIC)
- Exceedance maps and the average accumulated exceedance (AAE)
- Uncertainty, and a generic Canadian permitting context (Athabasca, Kitimat) with no invented site numbers
- A 10-question quiz companion at `quiz.html`, with explanations and sources

Calculator defaults are an illustrative worked example, not measurements from any real site.

## Source

UNECE Convention on Long-range Transboundary Air Pollution. (2024). *Manual on methodologies and criteria for modelling and mapping critical loads and levels and air pollution effects, risks, and trends* (Update 2024; Texte 123/2024). German Environment Agency. Official PDF: https://www.umweltbundesamt.de/system/files/medien/11850/publikationen/123_2024_texte_manual_on_methodologies_and_criteria.pdf

Bobbink, R., Loran, C., & Tomassen, H. (Eds.). (2022). *Review and revision of empirical critical loads of nitrogen for Europe*. German Environment Agency.

## Files

- `index.html`: the app, self-contained, no dependencies
- `quiz.html`: the quiz companion, self-contained
