# MH370 and the final eight seconds

**How the starting time of a flight simulation changes the inferred descent and search area**

## Abstract

Did MH370 have to roll past vertical to produce its last satellite signals? We tested seven reconstructed flight histories with a model that allows the aircraft to rotate freely in three dimensions. When the model began at the last transmission, 166 of 455 runs crossed 90° of tilt. When it began 8.027 seconds earlier, 131 runs reproduced the final signal within the assumed tolerances. **None of those 131 crossed 90° of tilt.**

The difference shows how strongly the inferred descent depends on when the model takes over. The simulations support a review of historical sonar records around 34.4°–34.6° S, 93.4°–93.7° E. They cannot establish where the aircraft struck the water.

![Two starting times for the rotational model. Zero of 131 compatible early starts inverted, compared with 166 of 455 late starts.](burst-comparison.png)

*Figure 1. The earlier experiment requires the simulated aircraft to reproduce the final transmission. The later experiment starts from a state already fitted to that transmission. The two percentages therefore answer different questions.*

## 1. What the satellite recorded

The [released satellite log](https://www.mot.gov.my/en/Laporan%20MH%20370/MH370%20Data%20Communication%20Logs.pdf#page=41) records signal timing and frequency. Burst timing offset (BTO) constrains distance through the satellite link. Burst frequency offset (BFO) helps constrain motion, including vertical speed, but also reflects equipment frequency errors. Neither measurement directly gives bank angle.

| UTC on 8 March 2014 | Recorded BFO | Recorded BTO | BTO used in the model |
|---|---:|---:|---:|
| 00:10:59.928 | 252 Hz | 18,040 µs | 18,040 µs |
| 00:19:29.416 | 182 Hz | 23,000 µs | 18,400 µs |
| 00:19:37.443 | −2 Hz | 49,660 µs | 18,410 µs |

For the final two messages we subtract 4,600 µs and 31,250 µs respectively. The last correction remains uncertain. Following [Holland’s analysis of oscillator warm-up](https://arxiv.org/abs/1702.02432), we allow linked frequency offsets across the two transmissions. The actual oscillator state is unknown.

## 2. Could the aircraft recover without pilot input?

We varied inertia, aerodynamic stability, damping and drag across 65 parameter combinations for each history. The terminal model integrates three components of motion and three of rotation. It prescribes neither a bank history nor a timed loss of lift after the transition. Tilt measures the angle between the aircraft’s downward axis and local vertical. Both pitch and roll can change it.

![Three oblique views of simulated paths from the last transmission to sea level.](traces.png)

*Figure 2. Selected simulations from the final transmission. Dark dots mark the starting states and orange dots mark sea-level crossings. Each panel uses a separate scale.*

Of the 166 late-start runs that crossed 90°, **18 temporarily recovered**. We counted recovery only if tilt returned below 30° and vertical speed stayed below 25 m/s in magnitude for at least five seconds. This test cannot establish a sustained glide.

A major limitation is structural loading. In 448 of 455 late starts, the model exceeded a 2.5 g reference. We continued integrating an intact aircraft even under extreme loads. The [ATSB end-of-flight analysis](https://www.atsb.gov.au/sites/default/files/media/5773389/ae-2014-054_mh370-search-and-debris-update_aug2017.pdf#page=12) provides context for the limits of such simulations. The model cannot determine whether MH370 broke apart.

## 3. Where the simulated paths reached sea level

All seven histories retained at least one compatible continuation in the earlier experiment. The table gives their weighted centres. The radius encloses 90% of the simulated crossings for that history, counting each accepted run equally. It measures variation within the experiment and excludes many sources of real-world uncertainty.

| History | Mean position | Runs | Radius | Combined weight |
|---|---|---:|---:|---:|
| 4561 | 34.392° S, 93.636° E | 26 | 32.7 km | 34.74% |
| 8781 | 33.493° S, 94.638° E | 24 | 8.2 km | 30.11% |
| 8503 | 21.885° S, 103.599° E | 19 | 13.1 km | 12.21% |
| 998 | 31.398° S, 96.847° E | 20 | 16.1 km | 10.27% |
| 16370 | 29.486° S, 98.651° E | 16 | 11.7 km | 7.86% |
| 8075 | 35.866° S, 91.808° E | 16 | 32.0 km | 3.29% |
| 16117 | 29.042° S, 98.935° E | 10 | 14.3 km | 1.51% |

![Latitude and longitude of simulated crossings with a close-up of overlapping paths near 34.5 degrees south.](regions.png)

*Figure 3. Teal points show the 131 compatible early starts. Orange points come from a separate, wider experiment. The right panel enlarges the area near 34.5° S.*

A wider screen of 131,072 trials yielded five additional histories. Two produced crossings near history 4561. The closest pair lay approximately 1.2 km apart. These histories share upstream data, so the overlap gives a reason to inspect survey records but carries limited independent evidential weight.

## 4. How search history and drift change the result

We combined each flight weight with an assumed probability of missed detection and a debris-drift score. The latter uses the geometric mean of simulated encounter rates near Réunion, Mauritius and Pemba. The main drift experiment comprised 116,608 trajectories across 911 simulated origins. An encounter means passage within 100 km during the 60 days before discovery. It does not establish beaching.

![The 30 to 35 degree south band falls from 70.83 percent to 24.87 percent after search history, then rises to 75.12 percent after drift.](weights.png)

*Figure 4. Each bar redistributes the weight of the same 131 runs. The last bar excludes runs outside illustrative load and speed bounds.*

The main result depends on two competing assumptions. Of 131 crossings, 112 lie within [historical survey outlines](https://github.com/lilani-dk/mh370-open-search-map/tree/d9d8943f4fddbfee7c0874231649e02293fa0b30/layers). Assuming 95% detection there, reduced to 70% on slopes above 10°, moves much of the weight toward history 8503. Its simulated debris rarely approaches the recovery sites, which shifts weight south again.

**The 75.12% share for 30°–35° S is conditional on the seven histories and these assumptions.** The effective sample size is only 4.09 histories. Changing the debris encounter radius from 50 to 200 km shifts the share from 61.97% to 79.01%. No reliable absolute probability for the wreck location follows from these numbers.

## 5. The northern alternative

A separate experiment revisited a previously simulated endpoint near 26.52° S, 100.98° E. No direct trial among 12,288 passed all three late tests. Switching to the rotational model at the first log-on burst yielded 16 compatible runs out of 1,184 continuations, without an imposed lift reduction.

The crossings spanned **26.255°–26.411° S and 100.942°–101.091° E**. Two lay within 3 km of the proposed northern corridor. None came within 10 km of the earlier endpoint. Increasing starting roll by 2° retained only five matches. Because we deliberately selected one northern flight, these counts cannot establish northern versus southern odds.

## 6. Conclusion

The final satellite measurements admit simulated descents that remain upright. The strongest test of that finding would start the rotational equations before either engine fails and carry them continuously through both messages. The current model changes equations at an observation time for analytical convenience.

For a survey review, the two southern areas raise different questions. Near **34.5° S, 93.5° E**, several histories overlap. Near **33.49° S, 94.64° E**, the simulated crossings are more concentrated and the history ranks first after the stress screen. Both areas intersect mapped survey coverage. For either, the decisive records would be vehicle navigation tracks, sonar swaths, data-quality exclusions and repeat passes. Vessel positions alone cannot resolve coverage.

---
