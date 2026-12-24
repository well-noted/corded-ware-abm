# Corded Ware households, graves and patrilines: ODD description

Model: `corded-ware.nlogox` (NetLogo 7.0.4), version 1.0.0, revision 1 (tag `v1.0.0-rev1`). Author: Thomas Tuoti.

The model description follows the full level of OMF's ODD protocol, a standard format or lingua franca for describing models (the standard is a draft dated 1 November 2026 with no DOI yet; it builds on the ODD protocol of Grimm et al. 2020).

Contents: Summary ODD; 1. Purpose and patterns; 2. Entities, state variables, and scales; 3. Process overview and scheduling; 4. Design concepts; 5. Initialization; 6. Input data; 7. Submodels.

## Summary ODD

A complete, detailed model description, following OMF's ODD (Overview, Design concepts, Details) protocol (Reference: Grimm et al. 2020; the OMF draft has no DOI yet), is given at https://github.com/well-noted/corded-ware-abm/blob/main/ODD.md (this file).

The basic idea underlying the model is that family lines passed from father to son can narrow to one for different reasons, and that the graves of the dead record only part of what happened. Households herd, marry, have children, compete, and bury their dead with goods.

The overall purpose of our model is to compare mechanisms that could have narrowed the Y-chromosome lineages of the Bohemian Corded Ware between about 2900 and 2300 BCE. Specifically, we are addressing the following questions:

- Can competitive takeover, out-migration with a later arrival, or neutral drift each produce the narrowing?

- Could grave wealth, the ages of the buried, or a small ancient-DNA sample tell these mechanisms apart?

To consider our model realistic enough for its purpose, we use the following patterns: trends in grave wealth and inequality and in the ages of the buried (Nørtoft and Rohrlach 2026), and the early and late Y-lineage counts of Papac et al. (2021). The model reproduces some of these and not others (section 1).

The model includes the following entities: people, households, alliance links, grave records, and patches of an invented river basin. They are characterized by the state variables listed in section 2. The basin is 41 by 31 patches of about 1 km; one time step is one year, and a run covers 600 years.

The most important processes of the model, which are repeated every time step, are `update-climate`, `grow-herds`, `exchange`, `marry`, `reproduce`, `age-and-die`, `fission-and-move`, `migrate`, `compete`, and `record`.

The most important design concepts of the model are the conversion of herds into renown through funeral feasts, the emergence of lineage dominance and grave inequality from household demography, and the difference between what a grave displays and what a household owned.

The model is initialized with 20 founding households of early family lines on an invented basin whose pasture varies with a random seed. Model dynamics are driven by no input time series; a table of grave-good types is read at setup, and the climate steps are written into the code.

Key processes in the model are `feast-and-bury` (the funeral, the grave, and the renown it earns), `compete` (contests between neighboring households), `migrate` (arrivals and departures, by mechanism), and the grave-wealth index.

## 1. Purpose and patterns

### Purpose

Nørtoft and Rohrlach (2026) read the Czech Corded Ware graves as showing little display at first and more competition from about 2700 BCE. Ancient DNA from Bohemia shows five Y-chromosome lineages among early Corded Ware men and almost only R1a-M417 among late ones (Papac et al. 2021). The model asks how the narrowing could happen, and whether the graves could tell us. It is a tool for comparing mechanisms in an invented basin, not a reconstruction of any settlement.

The `narrowing-mechanism` chooser selects:

- `takeover`: R1a-M417 households arrive, are more ambitious, and win contests;

- `out-migration`: households of early lines leave, and R1a-M417 households keep arriving, with no advantage;

- `drift`: the same small arrival as `takeover`, with no advantage and no emigration;

- `mixed`: `takeover` together with a weighted share of the `out-migration` departures and arrivals.

### Patterns and how the model fares

The results below come from 20 seeded runs (`seed` 1 to 20) of each of `takeover`, `out-migration`, and `drift` at the default settings, and 20 more of `takeover` with `adorn-daughters?` on. They are saved in `analysis/data/claim-runs.csv` and recomputed in `analysis/corded-ware-analysis.ipynb`. No claim runs are reported for `mixed`.

| Pattern or question | takeover | out-migration | drift | Fit |
|---|---|---|---|---|
| R1a-M417 holds at least 90 % of men by 2475 BCE (runs of 20) | 11 (7 runs below half) | 20 | 0 (median share 20 %) | Fits in part. Out-migration narrows the lines in every run, takeover in little more than half. Drift does not, in line with Papac et al.'s rejection of drift for population sizes of 100 to 10,000. |
| Mean adult grave wealth rises early < middle < late (p. 245; runs of 20) | 20 | 19 | 17 | Direction fits. The size does not: the median late mean is about 1.1 to 1.2 times the early one, against about 2.6 times in the paper. |
| Relative inequality falls while absolute inequality rises, then holds (Fig. 12, p. 243; runs of 20) | 6 | 1 | 0 | Does not fit. The median relative Gini falls from early to middle, but the median absolute Gini does not rise there (0.92 to 0.97 of its early value). |
| Age pattern of the buried (Fig. 10, p. 240; runs of 20) | 0 | 0 | 0 | Does not fit (below). |
| Early sample of 11 men: median number of R1a-M417 (Papac et al.: 3, with 5 lineages) | 1 | 4.5 | 1 | Does not fit well. The number of lineages cannot be matched: the model has four Y-haplogroup labels, so a sample holds at most 4. |
| Late sample of 11 men: median number of R1a-M417 (Papac et al.: 10) | 8 (8 runs with 10 or 11) | 11 (20 runs) | 2 (0 runs) | Out-migration fits; takeover fits only in part; drift does not. |
| A reproductive advantage of R1a-M417 men of 15.79 % (4.12 to 44.42 %) per generation, as estimated for selection in a closed population (Papac et al.) | median 2 % (7 runs in the interval) | median 35 % (12 runs) | median 1 % (5 runs) | Takeover does not fit. Out-migration, where no line has an advantage, lands in the interval more often than takeover does. |
| A girl has the richest late child grave (p. 240; runs of 20) | 20 | 18 | 20 | The observation is matched, but girls' ornaments come in many items, so this does not show that families invested in daughters. |

The paper's age shares and the model's medians under `takeover` (percent of the buried):

| Phase | Source | 0 to 9 | 10 to 19 | 20 to 39 | 40 and over |
|---|---|---|---|---|---|
| early | paper | 27.0 | 10.8 | 24.3 | 37.8 |
| early | model | 38.6 | 17.0 | 21.3 | 23.1 |
| middle | paper | 17.9 | 7.7 | 56.4 | 17.9 |
| middle | model | 37.9 | 18.7 | 20.7 | 22.6 |
| late | paper | 31.3 | 12.1 | 37.4 | 19.2 |
| late | model | 36.2 | 21.4 | 20.2 | 22.0 |

The model's age shares barely change between phases, and many more juveniles are buried than in the paper; the middle-phase peak of adults aged 20 to 39 does not appear. The cause has not been established.

With `adorn-daughters?` on (20 further `takeover` runs), a girl again has the richest late child grave in all 20, the same count as with it off. The switch raises the late non-adults' median absolute Gini (0.46 against 0.36).

### Questions without data to fit

- **Lineage and wealth.** In the middle phase, R1a-M417 men's graves were clearly richer than other men's (rank-biserial correlation of 0.3 or more) in 10 `out-migration` runs, 4 `takeover` runs, and no `drift` run. Richer R1a-M417 graves would therefore not by themselves show a takeover. On only 6 sampled graves, the link appeared in 6 `takeover` runs.

- **Order of decline.** Under `out-migration` the early lines' men's graves thin out before R1a-M417 arrives (median of about 71 per 25 years at 2850-2800 BCE, about 23 at 2750-2725 BCE; a fall of 30 % or more in all 20 runs). Under `takeover` (about 24 to 56) and `drift` (about 71 to 128) they grow until the newcomers come (no run with such a fall).

- **Traces in the graves.** `takeover` and `out-migration` differ by more than one pooled standard deviation in 7 of 12 combinations of phase and wealth measure, among them the middle phase's adult mean and the late non-adults' absolute Gini. Whether such differences could be seen at the paper's sample sizes is not tested.

## 2. Entities, state variables, and scales

**Entities:** people (breed `people`), households (breed `households`), alliance links (link breed `allies`), grave records (list items), patches, and the observer.

**Spatial scale.** 41 by 31 patches (`pxcor` -20 to 20, `pycor` -15 to 15), not wrapping. A patch is read as about 1 km. The terrain is abstract: a winding river with good pasture and poorer uplands, with four cemeteries, A to D, along it. A is the excavated one.

**Temporal scale.** One tick is one year. A run covers 600 years, from 2900 to 2301 BCE. Graves are grouped in three phases: early (2900 to 2701 BCE), middle (2700 to 2476 BCE), and late (2475 to 2301 BCE).

Households and people carry `line` (patriline number; integer, 1 or more) and `clade` (Y-haplogroup label: R1b-L151, Q1b, I2, or R1a-M417; text).

### People

| Variable | Meaning (units) | Static or dynamic | Type | Range |
|---|---|---|---|---|
| `sex` | `"m"` or `"f"` | static | text | 2 values |
| `age` | age (years) | dynamic | integer | 0 or more |
| `line`, `clade` | patriline and haplogroup label; from the father; a wife takes her husband's (bookkeeping) | static for men | integer, text | as above |
| `hh` | household lived in | dynamic | agent | a household |
| `married?` | has a spouse | dynamic | boolean | true, false |
| `spouse` | the spouse | dynamic | agent or `nobody` | a person |
| `prenown` | personal renown; only men gain it | dynamic | number | 0 or more |
| `origin` | `"local"`, `"steppe-derived"`, `"GAC"` (Globular Amphora), or `"outside"` | static | text | 4 values |
| `adorn` | ornaments invested in a girl (with `adorn-daughters?`) | dynamic | number | 0 or more |

### Households

| Variable | Meaning (units) | Static or dynamic | Type | Range |
|---|---|---|---|---|
| `line`, `clade` | patriline and haplogroup label | static | integer, text | as above |
| `herd` | material wealth (animal units) | dynamic | number | 0 or more |
| `renown` | relational wealth | dynamic | number | 0 or more |
| `ambition` | 1, or 1 + the ambition advantage for arriving households under `takeover` and `mixed` | static | number | 1 to 4 |
| `home-cemetery` | nearest cemetery at founding | static | text | A to D |
| `arrived` | year founded or arrived (BCE) | static | integer | 2900 to 2301 |
| `n-members` | number of members, counted once a year (stored for speed) | dynamic | integer | 0 or more |

A household also has a position (its patch).

### Alliance links

| Variable | Meaning | Static or dynamic | Type | Range |
|---|---|---|---|---|
| ends | the two allied households | static | agents | households |
| `made` | year the alliance was made (BCE; used only for drawing) | static | integer | 2900 to 2301 |

### Patches

| Variable | Meaning | Static or dynamic | Type | Range |
|---|---|---|---|---|
| `pasture` | pasture quality | static | number | 0.12 to 1 |
| `cemetery-name` | A to D, or empty | static | text | 5 values |
| `left-site?` | a household left or died out here and no one has resettled it | dynamic | boolean | true, false |

### Grave records

One static record per burial, in the global list `graves`: grave number; year (BCE); cemetery; age; sex; patriline; clade; pit depth (cm); meat (kg); a count for each of the 15 grave-good types; and the household's herd and renown at the death. The last two are not observable in a real grave.

### Observer

| Variables | Meaning |
|---|---|
| `year`, `climate` | calendar year BCE; this year's climate index |
| `graves`, `next-grave`, `next-line` | grave list and counters |
| `mean-renown` | mean household renown, computed once a year |
| `contests`, `m417-contests`, `m417-displaced`, `m417-splits` | contest counts |
| `births`, `deaths`, `leavers` | running totals |
| `sons-15`, `men-exposure` | tallies for the reproductive advantage (R1a-M417 against the others) |
| `obs-households`, `obs-people`, `obs-men`, `obs-lines`, `obs-clade-shares`, `obs-m417-share`, `obs-graves`, `obs-phase`, `obs-adult-mean`, `obs-adult-gini`, `obs-adult-abs`, `obs-age-shares`, `phase-results`, `history`, `m417-2475` | values filled by `record` for monitors, plots, and experiments |
| `type-names`, `type-material`, `type-category`, `type-skill`, `type-travel`, `type-sex`, `type-from`, `type-to`, `type-base`, `type-count-max`, `type-exotic` | the grave-good table |
| `cemetery-patches`, `paper-age-shares`, `paper-wealth-mean`, `paper-abs` | cemeteries; published values read for the plots |
| `idx-rows`, `idx-tot1`, `idx-prestige`, `idx-bonus`, `idx-combined`, `idx-wealth6`, `idx-material5`, `idx-weights` | results of the last index computation |

`early-line-graves` and `rng-probe` are declared but not used by the model's processes.

### Parameters

Defaults are the values saved in the model file. Where "calibrated" is stated, the value was tuned during development toward the named behavior; it was not fitted statistically.

| Parameter | Definition (unit) | Default | Range (step) | How selected |
|---|---|---|---|---|
| `seed` | random seed | 1 | 1 to 1000 (1) | modeler's choice |
| `use-seed?` | seed the random-number generator at `setup` | on | on, off | modeler's choice |
| `narrowing-mechanism` | mechanism | takeover | takeover, out-migration, drift, mixed | the scenarios compared |
| `takeover-strong?` | under takeover and mixed, use `arrivals-a` 20, `ambition-advantage` 2, `status-effect` 0.5 in place of the sliders | off | on, off | the strong values takeover needed to narrow the lines; they equal the saved defaults |
| `arrivals-a` | R1a-M417 households arriving (takeover, drift, mixed) | 20 | 0 to 40 (1) | calibrated toward Papac et al.'s early count of 3 in 11 |
| `arrival-years` | years the arrivals are spread over, from 2725 BCE | 25 | 1 to 100 (1) | modeler's choice |
| `ambition-advantage` | added ambition of arrivals (takeover, mixed) | 2 | 0 to 3 (0.1) | calibrated so takeover reaches dominance |
| `conflict-mortality` | chance that each man aged 15 to 39 of the losing household dies in a contest | 0.05 | 0 to 0.3 (0.01) | modeler's choice |
| `displace-chance` | scales the chance a losing household is driven off | 0.4 | 0 to 1 (0.05) | calibrated |
| `emigration-rate` | yearly chance an early-line household leaves (per year) | 0.045 | 0 to 0.1 (0.005) | calibrated between the early DNA sample and a visible decline |
| `arrival-rate-b` | R1a-M417 households arriving per year (out-migration, mixed) | 0.4 | 0 to 3 (0.1) | modeler's choice |
| `mixed-weight` | weight on departures and continuing arrivals in mixed | 0.5 | 0 to 1 (0.1) | modeler's choice |
| `inheritance-share` | share of household renown kept when the head dies; also weights the display value of the dead under 20 | 0.3 | 0 to 1 (0.05) | mostly achieved status (pp. 247-248) |
| `elder-respect` | extra renown and display of older people | 1 | 0 to 3 (0.1) | gerontocratic early phase (p. 246) |
| `status-effect` | strength of the effect of relative renown on child mortality | 0.5 | 0 to 1 (0.05) | calibrated so that takeover works |
| `feast-share` | scales the share of the herd a funeral feast takes | 0.3 | 0 to 1 (0.05) | modeler's choice |
| `bridewealth` | animals paid per marriage (animal units) | 2 | 0 to 10 (0.5) | modeler's choice |
| `adorn-daughters?` | families invest in girls' ornaments | off | on, off | scenario switch |
| `gac-bride-share` | share of outside brides from Globular Amphora families before 2700 BCE | 0.3 | 0 to 1 (0.05) | modeler's choice; women of pre-Corded Ware ancestry are reported by Papac et al. |
| `fertility` | base yearly birth chance of a married woman aged 16 to 44 | 0.4 | 0.1 to 0.6 (0.01) | calibrated for slow growth |
| `outside-bride-chance` | chance a man with no local bride gets one from outside, per year | 0.5 | 0 to 1 (0.05) | modeler's choice |
| `infant-burial` | share of first-year deaths buried in the cemeteries | 0.4 | 0 to 1 (0.05) | small children are under-represented (p. 217); value is modeler's choice |
| `child-burial` | share of deaths at ages 2 to 9 buried in the cemeteries | 0.6 | 0 to 1 (0.05) | as above |
| `founding-households` | households at 2900 BCE | 20 | 4 to 40 (1) | modeler's choice |
| `max-households` | basin capacity; arrivals in takeover and drift may exceed it | 70 | 10 to 150 (1) | modeler's choice |
| `climate-shock?` | cold years at the start | on | on, off | the eruption of about 2900 BCE |
| `pasture-productivity` | multiplier on herd growth | 1 | 0.2 to 2 (0.1) | modeler's choice |
| `exchange-reach` | scales how far allies bring exotic goods | 1 | 0 to 3 (0.1) | modeler's choice |
| `index-level` | B (six measures) or A (prestige and count bonus only) | B | B, A | B is the paper's fuller index |
| `per-phase-weights?` | estimate prestige values separately by phase | on | on, off | follows the paper's procedure |
| `genomes-per-phase` | men per group in the simulated DNA sample (used by the experiments) | 11 | 2 to 50 (1) | Papac et al.'s group size |
| `sample-like-paper?` | plot statistics on as many adult graves as the paper had | off | on, off | diagnostic |
| `weights-from-all-graves?` | let child graves set prestige values too (deliberately wrong) | off | on, off | diagnostic |

The code also contains constants without sliders (mortality rates, growth rates, contest thresholds, distances); they are given in section 7 and are the modeler's choice.

## 3. Process overview and scheduling

`setup` seeds the generator (if `use-seed?`), reads the grave-good table and the published values, builds the basin, creates the founders, and calls `record`.

Each year, `go` runs the following in order. Within a process, agents act one at a time in random order unless stated otherwise.

1. `update-climate`: set this year's climate index.

2. `grow-herds`: herds grow and feed their households; renown decays.

3. `exchange`: alliances break and form.

4. `marry`: households in order of renown (highest first; ties by `who`) find brides for their unmarried men.

5. `reproduce`: births.

6. `age-and-die`: everyone ages a year and may die; each death may produce a funeral and a grave, and may pass on headship.

7. `fission-and-move`: empty households are removed, young men leave very large households, and sons found new households.

8. `migrate`: the mechanism's arrivals and departures.

9. `compete`: contests between neighbors (`takeover` and `mixed` only).

10. The year counts down by one, `record` updates the observed values (and summarizes a phase that has just ended), and the tick advances.

State changes take effect immediately (asynchronous updating). `go` stops when `year` reaches 2300. The **100 years** button (`go-100-years`) repeats `go` 100 times at most.

## 4. Design concepts

### Basic principles

Funerals convert material wealth (animals) into relational wealth (renown), which feeds back into marriage order, alliances, contests, and child survival (Nørtoft and Rohrlach 2026, pp. 219-221). Descent and residence pass through men. A grave shows display, not lived wealth; the model keeps both so they can be compared.

### Emergence

Lineage shares, grave inequality, and the ages of the buried emerge from household demography, funerals, and the mechanism. The mechanisms themselves (arrival dates, departure rates, the ambition advantage) are imposed.

### Adaptation

Households do not optimize or change their rules. They follow fixed rules that depend on their state: they marry when they can, split when large, spend more on funerals when their means and standing are higher, and contest weaker neighbors.

### Objectives

None are represented.

### Learning

None.

### Prediction

None.

### Sensing

Households know the renown and ambition of neighbors, free land within a set distance, and the basin's mean renown affects child survival. Men find brides anywhere in the basin. No information is noisy or delayed.

### Interaction

Marriage moves women between households and pays bridewealth. Alliances bring funeral guests and exotic goods. Contests move animals and land and kill young men. Households compete for free land.

### Stochasticity

Pasture noise, founder placement and family composition, alliances, brides, births, sex at birth, deaths, burial of children, grave goods, pit depth, departures, arrival sites, and contests are random. All draws come from NetLogo's generator, seeded by `seed` when `use-seed?` is on. The simulated DNA samples, the small grave sample, and the paper-sized samples are drawn inside `with-local-randomness` with seeds derived from `seed`, so sampling does not change the run.

### Collectives

Patrilines (households and men sharing a founding line) and clades. Households are explicit collectives of people.

### Observation

`record` computes everything the monitors and plots show without drawing from the main random-number generator, so watching a run does not change it.

- **Monitors:** year, phase, number of graves, households, people, family lines among men, R1a-M417 share of men, and adult Gini of the last closed phase. "Men" means males aged 15 or more.

- **Plots:** each line's share of men by year; adult mean wealth and absolute Gini by phase relative to the early phase, beside the paper's values; ages of the buried by phase, beside the paper's Figure 10. The wealth plot and the Gini monitor use the combined prestige score (level A), not the six-measure score.

- **Export:** `export-graves` writes the graves as a table (`graves-<seed>-<mechanism>.csv`) with the index values in a second file.

- **Experiments:** `claims-takeover`, `claims-out-migration`, `claims-drift`, and `claims-takeover-adorn` (seeds 1 to 20); `determinism-takeover`, `determinism-out-migration`, and `determinism-drift` (seeds 1 to 3); and `fixture` (the index on a made-up test table). The claim metrics use the six-measure score computed over all graves.

The claim results come from one setting per mechanism; no sensitivity analysis over the parameters is reported.

## 5. Initialization

At `setup` the year is 2900 BCE and there are no graves or alliances.

**Basin.** For each patch, with d the distance in `pycor` from a river line at 3 sin(9 `pxcor`) (angle in degrees), `pasture` = max(0.12, 0.95 - 0.055 d) + a uniform draw from [0, 0.08), capped at 1. The cemeteries are at `pxcor` -15 (A), -5 (B), 6 (C), and 16 (D), two patches above the river line.

**Households.** `founding-households` households are placed one at a time on random free patches with `pasture` above 0.6. A patch is free if it has no cemetery and no household on it or within a radius of 1.5. Clades are taken in turn from a shuffled list of eight (six R1b-L151, one Q1b, one I2), following Papac et al.'s eight early men who were not R1a-M417; with 20 households the proportions are therefore only approximately 6:1:1. Each household is its own patriline, with `herd` 10 to 15, `renown` 1, and `ambition` 1.

**People.** Each household starts with a married couple (man aged 25 to 39, origin local; woman aged 20 to 31, origin steppe-derived) and zero to two children aged 0 to 11 of either sex. `prenown` and `adorn` are 0.

The initial state differs between seeds in pasture noise, household sites, the order of clades, and family composition.

## 6. Input data

The model reads no time series that drive its dynamics. The climate steps are constants in the code.

**Read at setup and used in the dynamics:** `data/grave-good-types.csv`, a model assumption rather than measured data. Each type has a sex restriction (b both, m male, f female), a span of years BCE, a base rate, a maximum count, an exotic flag, and making and travel hours used by the index.

| Type | Sex | Years BCE | Base | Max. count | Exotic | Making h | Travel h |
|---|---|---|---|---|---|---|---|
| amphora | b | 2900-2476 | 0.30 | 1 | no | 9.5 | 0 |
| beaker | b | 2900-2300 | 0.55 | 3 | no | 4.25 | 0 |
| jug | b | 2700-2300 | 0.30 | 2 | no | 6 | 0 |
| cup | b | 2700-2300 | 0.25 | 2 | no | 3 | 0 |
| bowl | b | 2475-2300 | 0.25 | 2 | no | 3.5 | 0 |
| axe_hammer | m | 2900-2300 | 0.35 | 1 | no | 60 | 6 |
| flat_axe | m | 2900-2300 | 0.15 | 1 | no | 25 | 6 |
| flint_blade | b | 2900-2300 | 0.30 | 2 | no | 3 | 10 |
| baltic_flint | b | 2900-2300 | 0.15 | 2 | yes | 3 | 120 |
| arrowhead | m | 2900-2300 | 0.10 | 4 | no | 1.5 | 10 |
| mace_head | m | 2700-2300 | 0.05 | 1 | no | 40 | 20 |
| shell_beads | f | 2900-2300 | 0.30 | 60 | no | 0.5 | 25 |
| dog_teeth | f | 2900-2401 | 0.25 | 20 | no | 0.75 | 0 |
| boar_tusk | m | 2900-2300 | 0.08 | 1 | no | 2 | 0 |
| copper_ornament | f | 2550-2300 | 0.15 | 6 | yes | 30 | 90 |
| copper_neck_ring | f | 2475-2300 | 0.03 | 1 | yes | 120 | 90 |

**Read only for comparison and testing** (not used by the dynamics):

- `data/nr2026-fig10-age-shares.csv`, `data/nr2026-fig12-inequality.csv`, and `data/nr2026-wealth-summary.csv`: values digitized or taken from the text of Nørtoft and Rohrlach (2026), CC BY 4.0, for the plots.

- `data/qw-fixture-graves.csv` and `data/qw-fixture-types.csv`: a made-up grave table for testing the index (CC0 1.0).

`data/papac2021-y-summary.csv` and `data/papac2021-y-lineages.csv` hold published lineage data for comparison; the model does not read them. The second splits men by the midpoint of their date ranges, so its counts differ from Papac et al.'s own groups. Each data file has a `.dictionary.toml` giving its source and license. The model's code and documentation are under the GNU General Public License, version 3 or later (`LICENSE`); third-party data keep their own licenses.

## 7. Submodels

### `update-climate`

The climate index is 0.6 while `year` is above 2880 and `climate-shock?` is on; otherwise 0.95 while `year` is above 2700, 1.1 while above 2475, and 1.0 afterward.

### `grow-herds`

`mean-renown` (at least 0.1) and each household's `n-members` are computed. Then, with cap = 40 × the patch's `pasture`:

herd ← max(0, herd + (0.25 herd (1 - herd / cap) + 0.6 pasture) × climate × `pasture-productivity` - 0.03 `n-members`)

and renown ← 0.97 renown.

### `exchange`

Each alliance breaks with chance 0.03. Each household then, with chance 0.08 × ambition × (1 + renown / 10), allies with a random household within 12 patches to which it is not yet allied.

### `marry`

Households take turns from highest to lowest renown. Each unmarried man aged 20 or more takes a random unmarried woman aged 16 or more from any other household, however far. Neither side has an upper age limit, so a widow of any age can be chosen. His household pays `bridewealth` (or what it has) to hers. If there is none, with chance `outside-bride-chance` a new bride aged 18 to 23 arrives, and the household gives up `bridewealth` (or what it has), which no household receives; her origin is GAC with chance `gac-bride-share` while `year` is above 2700, and outside otherwise. A wife moves into her husband's household and takes his `line` and `clade`. Widowed people can marry again.

### `reproduce`

Each married woman aged 16 to 44 gives birth with chance `fertility` × (0.5 + 0.5 food), where food = min(1, herd / max(1, 0.8 `n-members`)). The child is male or female with equal chance, joins the mother's household, and takes the father's `line` and `clade`.

### `age-and-die`

Each person's age rises by one. Men aged 20 or more gain `prenown` 0.02 a year, plus 0.05 × `elder-respect` from age 40. With `adorn-daughters?`, girls aged 5 to 15 gain `adorn` 0.02 × ln(1 + herd).

The person then dies with a yearly chance set by age (`base-mortality`): 0.15 in the first year of life, 0.05 at ages 2 to 4, 0.015 from 5 to 14, 0.02 from 15 to 39, 0.04 from 40 to 59, and 0.12 from 60. The age is raised before the death check, so a person in the first year of life has `age` 1 at that point and gets the first-year rate; this covers that year's newborns and founders' or arrivals' children created at age 0. The chance is multiplied by 1.5 if herd < 0.3 `n-members`, and for children under 15 by (mean-renown / max(0.1, renown)) ^ `status-effect`, kept within 0.5 to 1.5.

Between 2725 and 2476 BCE the model also counts, for R1a-M417 and for all other lines, boys reaching 15 and man-years lived between ages 20 and 44.

#### Death and burial (`die-and-bury`)

A spouse is freed. The dead are buried if aged 10 or more; at ages 2 to 9 with chance `child-burial`; and at age 1 (death in the first year) with chance `infant-burial`. A man aged 20 or more with no older man in the household counts as its head, and his death triggers `inherit`. The death of the last member removes the household and marks its site as left.

#### The funeral and grave (`feast-and-bury`)

A display value d is computed from the household's means (m = ln(1 + herd) / 3) and, for people aged 40 or more, an elder term (e = `elder-respect` × (age - 40) / 20; otherwise 0):

- men aged 20 or more: d = 0.5 + `prenown` / 5 + m + e;

- women aged 20 or more: d = 0.4 + 0.7 (`prenown` / 5 + m) + 0.5 e (women's `prenown` stays 0);

- people under 20: d = 0.1 + `inheritance-share` × renown / 10 + `adorn`.

Each grave-good type allowed by the year and sex enters with chance 1 - exp(-base × d), with d halved in this formula for people under 20. For exotic types the chance is multiplied by min(1, alliances × `exchange-reach` / 6). The number of items is 1 + a random integer below max(1, round(maximum count × min(1, d / 3))).

The feast uses herd × 0.25 × `feast-share` × d / (1 + d) animals. These are removed from the herd; meat = 50 kg per animal, rounded. The household gains renown `ambition` × (0.5 feast + 0.1 × number of items), and each of its men aged 20 or more gains `prenown` 0.05 × feast. Pit depth in cm is round(20 + 3 guests × min(1, d / 2) + a uniform draw from [0, 10)), where guests are the household's alliances plus its members. The grave goes to the household's home cemetery.

#### `inherit`

Household renown is multiplied by `inheritance-share`. The herd stays with the household, and no particular heir is chosen. `inherit` runs after the funeral, so the renown earned by that funeral is reduced too.

### `fission-and-move`

1. Households with no members are removed and their sites marked as left.

2. In households of more than 20, each unmarried man aged 20 to 29 leaves the basin with chance 0.3.

3. A household with at least two married men and at least 8 members picks its married man with the highest `who`. If a free patch with `pasture` above 0.3 lies within 10 patches and there are fewer than `max-households` households, he founds a household there (`split-off`). Otherwise, if the household has more than 14 members, he and his wife leave the basin.

People who leave get no grave.

#### `split-off`

The new household has the same `line`, `clade`, and `ambition`. The son moves with his wife and, each with chance 0.5, children under 12 of his patriline in the household. The new household gets 40 % of the herd and 30 % of the renown; the old one keeps 60 % of the herd and its renown.

### `migrate`

**`takeover`, `drift`, and `mixed`:** `arrivals-a` households of R1a-M417 arrive in years spread evenly from 2725 BCE: arrival number i (from 0) comes in year 2725 - floor(i × `arrival-years` / `arrivals-a`).

**`out-migration` and `mixed`:** with weight w (1, or `mixed-weight` in `mixed`), each household not of R1a-M417 leaves with chance `emigration-rate` × w in years from 2800 to 2476 BCE (`leave-land`). From 2725 to 2476 BCE, `arrival-rate-b` × w households of R1a-M417 arrive per year (the fraction as a probability), only while there are fewer than `max-households`.

#### `arrive`

A new household settles the free patch with the best pasture. It gets the mean herd and renown of the existing households, a married couple and children as in Initialization, and `ambition` 1, or 1 + `ambition-advantage` under `takeover` and `mixed`.

#### `leave-land`

All members leave without graves, the site is marked as left, and the household is removed.

### `compete`

Runs only under `takeover` and `mixed`, from the first year, so early lines also contest each other. Each household picks a random household with a different patriline number within 6 patches; the two can belong to the same clade. A contest happens if its renown × ambition exceeds 1.5 times the rival's and its renown exceeds 2. Then:

1. Each of the rival's men aged 15 to 39 dies with chance `conflict-mortality`, and each of the winner's with a quarter of that (with burial and inheritance as above).

2. If the rival still exists, the winner takes 20 % of its herd and gains renown 0.5.

3. With chance `displace-chance` × (1 - rival strength / winner strength), where strength is renown × ambition, the rival is driven off. The winner's man aged 16 or more with the highest `who`, if the household has at least two members, founds a household on the rival's site (`split-off`).

### `record` and `close-phase`

`record` counts households, people, and men, and each clade's share of men; every 25 years it appends a summary to `history`; and it stores the R1a-M417 share at 2475 BCE. When a phase ends, `close-phase` computes the index on that phase's graves and stores the adult mean, Gini, and absolute Gini of the combined prestige score (level A), and the share of graves in each age class. With `sample-like-paper?`, only 29, 40, and 77 randomly drawn adult graves (early, middle, late) enter these statistics. `finish` does nothing further.

### The grave-wealth index (`compute-index`)

The index follows the QuantWealth approach (Nørtoft 2022; Nørtoft and Rohrlach 2026). A grave counts as adult if the person was 20 or older.

**Prestige (level A).** For each grave, TOT+1 is 1 plus the number of types present. A type's weight is the mean TOT+1 of the adult graves holding it (of the non-adult graves, for types found only with them). A grave's prestige is 1 plus the weights of its types; its count bonus is the sum over its types of (√count - 1); the combined score is their sum. With `per-phase-weights?`, weights are computed within each phase.

**Six measures (level B).** For each grave: prestige (without the bonus); making time (count × hours, summed); scarcity (for each type present, the number of graves divided by the number holding it, summed); travel time (count × hours, summed); meat; and pit depth (a missing depth takes the median). The first five are transformed by asinh(x) = ln(x + √(x² + 1)). Each of the six is rescaled to 0-1 over the graves scored, and they are summed (`wealth6`, 0 to 6). `material5` is the sum without depth, used for non-adults.

**Inequality.** For n scores sorted from lowest to highest, x_1 to x_n, G = 2 Σ i x_i / ((n - 1) Σ x_i) - (n + 1) / (n - 1), and the absolute Gini is G times the mean.

The `fixture` experiment prints the index values for the test table; `analysis/tools/qw_reference.py` computes the same index independently for comparison.

### Measures used by the experiments

- **R1a-M417 share:** among men alive at 2475 BCE, and among men's graves (age 15 or more) in two date ranges.

- **Early-line graves:** men's graves of the other lines per 25 years.

- **Lineage and wealth:** the rank-biserial correlation of `wealth6` between R1a-M417 and other adult men's graves of the middle phase, on all of them and on 6 drawn at random.

- **Simulated DNA sample:** `genomes-per-phase` men's graves (age 15 or more) from before 2600 BCE and as many from 2600 BCE on; the number of R1a-M417 men and of distinct clades (the four Y-haplogroup labels, not patriline numbers) in each.

- **Reproductive advantage:** boys reaching 15 per man-year aged 20 to 44, R1a-M417 relative to the other lines, minus 1, over 2725 to 2476 BCE.

- **Richest late child:** whether the highest `material5` among late graves of ages 1 to 19 is a girl's.

## References

- Grimm, V., Railsback, S. F., Vincenot, C. E., et al. (2020). The ODD protocol for describing agent-based and other simulation models: A second update to improve clarity, replication, and structural realism. *Journal of Artificial Societies and Social Simulation* 23(2): 7. doi:10.18564/jasss.4259

- Grave data and method: Nørtoft, M. and Rohrlach, A.B. (2026). Cooperation and Competition: Changes in Wealth, Power, and Patrilines in the Czech Corded Ware Culture. *Journal of Neolithic Archaeology* 28: 215-263. doi:10.12766/jna.2026.7. Page numbers above refer to this article.

- Papac, L. et al. (2021). Dynamic changes in genomic and social structures in third millennium BCE central Europe. *Science Advances* 7: eabi6941. doi:10.1126/sciadv.abi6941

- Nørtoft, M. (2022). A new framework for quantifying prehistoric grave wealth. *Journal of Computer Applications in Archaeology* 5: 123-139. doi:10.5334/jcaa.86
