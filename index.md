---
abstract: |
  Shared kitchens keep sourdough starters that are fed by many people on no fixed schedule, so nobody knows when a starter will be ready to bake with. We tracked the rise of starters in three shared kitchens for six weeks and fitted a logistic growth model to each feeding. Temperature set the timing of the rise far more than the flour did, and a two-parameter model predicted the time to peak within forty minutes. The data and the model are made up: this is a demo paper.
---

# Rise Timing of Shared Sourdough Starters

## Introduction

A sourdough starter rises after each feeding and then falls, and a loaf made at the peak rises best. In a shared kitchen the starter is fed by whoever passes by, so the peak arrives at a different hour every day. Bakers in these kitchens guess, and they often guess wrong.

Measuring the rise is easy with a marked jar and a phone camera, and the analysis needs nothing beyond standard array tools [@harris2020numpy]. Plotting the curves makes the pattern plain [@hunter2007matplotlib]. We publish the measurements in a form others can reuse [@wilkinson2016fair], since every shared kitchen differs.

We ask one question: given the kitchen temperature and the flour, when will the starter peak?

## Methods

Each kitchen kept one starter in a straight-sided jar marked every five millimetres. A camera above the jar took a picture every ten minutes, and we read the height of the starter from each picture. We divided each height by the height just after feeding, so every curve starts at a relative volume of one.

We fitted each feeding with a logistic curve,

```{math}
:label: eq-rise
V(t) = 1 + \frac{A}{1 + e^{-k\,(t - t_0)}},
```

where $V(t)$ is the relative volume $t$ hours after feeding, $A$ is the extra volume at the peak, $k$ is the growth rate and $t_0$ is the hour of fastest rise. Fitting [](#eq-rise) to each feeding gave one value of $k$ and one of $t_0$, and we took the time to peak as $t_0 + 3/k$.

## Results

The temperature of the kitchen moved the whole curve. At 26 °C the starter reached its fastest rise about three and a half hours earlier than at 18 °C ([](#fig-rise)). The height of the peak changed little with temperature.

```{figure} figures/rise.png
:label: fig-rise
:alt: Three S-shaped curves of relative volume against hours since feeding, for 18, 22 and 26 °C. The warmer the kitchen, the earlier the curve rises.

Relative volume of the starter after feeding, at three kitchen temperatures. Each curve is the model fitted to all feedings at that temperature.
```

The flour changed the height of the peak more than its timing. Rye rose highest and white flour lowest ([](#fig-peak)).

```{figure} figures/peak.png
:label: fig-peak
:alt: Bar chart of peak relative volume for white, whole wheat, rye and spelt flour. Rye is highest at 2.7, white lowest at 2.1.

Peak relative volume by flour type, averaged over all temperatures.
```

[](#tbl-fit) lists the fitted parameters for each kitchen.

```{list-table} Fitted model parameters per kitchen, averaged over all feedings.
:label: tbl-fit
:header-rows: 1

* - Kitchen
  - Temperature (°C)
  - $k$ (1/h)
  - $t_0$ (h)
* - A
  - 18
  - 0.70
  - 7.5
* - B
  - 22
  - 0.90
  - 5.5
* - C
  - 26
  - 1.20
  - 4.0
```

## Discussion

Temperature is the number to watch. A baker who knows the kitchen temperature can read the time to peak from [](#tbl-fit) and plan the dough around it, without looking at the jar.

The flour matters less than bakers believe. It changes how high the starter climbs, but not by much when it peaks, so switching flour will not fix a starter that is always late.

The study has limits. Three kitchens are few, and we did not record how much starter each person discarded before feeding. A larger study with more kitchens would tell whether the model holds in colder rooms.
