# Critical Loads and Levels

**Live site:** [neilbeckwith.github.io/critical-loads](https://neilbeckwith.github.io/critical-loads/)

An interactive, single-page guide to critical loads and critical levels for air pollution effects on ecosystems, following the UNECE Convention on Long-range Transboundary Air Pollution (CLRTAP) Mapping Manual, Update 2024.

## What is in it

- Critical load vs. critical level, defined
- A model map separating the five approaches, which are separate models, not one combined model: simple mass balance (SMB), empirical nutrient nitrogen, critical levels for gases and ozone, surface-water SSWC and FAB, and dynamic models with target loads, each with its own inputs, criterion, and outputs
- An interactive SMB terrestrial acidity calculator, with sliders for base cation deposition and weathering, chloride deposition, net uptake, critical ANC leaching, nitrogen immobilization, uptake, denitrification fraction, acceptable nitrogen leaching, and sulphur and nitrogen deposition
- SMB acidity outputs: CLmax(S), CLmin(N), CLmax(N) and piecewise acidity exceedance (Regions 0 to 5). Modelled CLnut(N) and nutrient nitrogen exceedance are labelled as a separate nutrient criterion
- A canvas chart of the critical load function with the deposition point, protected region, and CLnut(N); tap the chart to move the deposition point
- Empirical CLnut(N) lookup calculator by ecosystem, using Table 5.1 ranges and reliability ratings (Bobbink et al., 2022), distinguished from modelled CLnut(N)
- Mapping workflow: receptors, gridding, EMEP deposition, percentiles
- Critical levels calculators: gas concentration lookup for SO2, NOx and NH3, plus simplified ozone AOT40 and POD accumulations with their simplifications stated
- Surface-water models SSWC and FAB, as their own section, with an SSWC surface-water acidity calculator and a FAB lake-catchment S and N acidity calculator
- Dynamic models and target loads, as their own section, plus a simplified first-order recovery calculator explicitly labelled as not VSD or MAGIC
- Exceedance maps and the average accumulated exceedance (AAE)
- Uncertainty
- A vector flux field at `field.html`: gross industry emission flux, controls, plume transport, wet and dry deposition, retention and neutralization, and net exceedance of a critical load, framed for regulators, environmental risk assessment and industry permits
- A 10-question quiz companion at `quiz.html`, with explanations and sources

Each model has its own calculator, equations or lookup, criterion and disclaimer. Calculator defaults are illustrative worked examples, not measurements from any real site. Disclaimer: this is an illustrative teaching model. It does not replace empirical calibration, a region- or site-specific field study, measured soil, deposition and receptor data, or expert review for permitting. Each calculator implements only the model named in its section: SMB terrestrial acidity with a separate modelled nutrient-N criterion, empirical CLnut(N) lookup, critical levels, SSWC, FAB, and a simplified dynamic recovery illustration that is not VSD or MAGIC. The models are separate approaches and are not combined into one model.

## Source

UNECE Convention on Long-range Transboundary Air Pollution. (2024). *Manual on methodologies and criteria for modelling and mapping critical loads and levels and air pollution effects, risks, and trends* (Update 2024; Texte 123/2024). German Environment Agency. Official PDF: https://www.umweltbundesamt.de/system/files/medien/11850/publikationen/123_2024_texte_manual_on_methodologies_and_criteria.pdf

Bobbink, R., Loran, C., & Tomassen, H. (Eds.). (2022). *Review and revision of empirical critical loads of nitrogen for Europe*. German Environment Agency.

## Files

- `index.html`: the app, self-contained, no dependencies
- `field.html`: the vector flux field, self-contained
- `quiz.html`: the quiz companion, self-contained
