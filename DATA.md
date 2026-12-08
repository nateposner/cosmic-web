# Data: sources and every assumption

Everything the page shows comes out of one script, `tools/build_data.py`, which downloads the catalogs below and writes the files in `public/data/2mrs/`. This document records where the data comes from and every decision the script makes. If a parameter at the top of the script changes, change it here too.

## Sources

| What | Source | Used for | License |
|---|---|---|---|
| **2MASS Redshift Survey (2MRS)** | Huchra, J. P. et al. 2012, *ApJS* 199, 26. Project page http://tdc-www.harvard.edu/2mrs/. Fetched from VizieR, catalog [`J/ApJS/199/26`](https://cdsarc.cds.unistra.fr/viz-bin/cat/J/ApJS/199/26), table 3. | The galaxies: sky position, redshift (`cz`), K-band magnitude (`Ktmag`), morphology (`type`), 2MASS designation (`ID`), catalog name (`CAT`). | Published scientific catalog; free for use with citation. VizieR asks for acknowledgement ([terms](https://cds.unistra.fr/vizier-org/licences_vizier.html)). |
| **2MASS galaxy group catalog** | Tully, R. B. 2015, *AJ* 149, 171. VizieR [`J/AJ/149/171`](https://cdsarc.cds.unistra.fr/viz-bin/cat/J/AJ/149/171), table 5. | Which galaxies belong to the same group, and each galaxy's CMB-frame velocity. | As above. |
| **Updated Nearby Galaxy Catalog** | Karachentsev, I. D., Makarov, D. I. & Kaisina, E. I. 2013, *AJ* 145, 101. CDS [`J/AJ/145/101`](https://cdsarc.cds.unistra.fr/viz-bin/cat/J/AJ/145/101), table 1. | Measured (not redshift) distances for galaxies within 11 Mpc. | As above. |
| **OpenNGC** | Mattia Verga, https://github.com/mattiaverga/OpenNGC | NGC, IC and Messier numbers and popular names ("Andromeda Galaxy") for galaxies whose 2MRS name column lacks one. | CC BY-SA 4.0. The names in `details.json` that come from it are covered by that license. |
| **SIMBAD** | Wenger, M. et al. 2000, *A&AS* 143, 9. https://simbad.cds.unistra.fr/ | Sky position and redshift of each landmark cluster. | Free with acknowledgement. |
| **Local Void position** | Tully, R. B. et al. 2019, *ApJ* 880, 24, Table 1. | Position of the Local Void label. | Published paper. |

Acknowledgement requested by CDS: *This research has made use of the VizieR catalogue access tool and the SIMBAD database, CDS, Strasbourg, France.*

## What is real and what is estimated

- **Measured:** each galaxy's direction on the sky, its redshift, its apparent brightness and its type.
- **Estimated:** its distance, and therefore its 3D position and its absolute brightness. For all but 140 galaxies the distance comes from redshift.
- **Computed for display:** the density colors (a density estimate) and the links (a nearest-neighbor graph). Neither is an observation.
- **Missing, deliberately:** the empty wedge through the map is the "zone of avoidance", where the Milky Way's disk hides what is behind it. 2MRS covers Galactic latitude |b| > 5° (|b| > 8° toward the Galactic center). Nothing has been added to fill it.

## From catalog to 3D position

Counts are from the build of 2026-10-12.

### 1. Selection

- 2MRS table 3 has 44,599 galaxies. **1,066 have no redshift** and cannot be placed; they are dropped.
- **461 galaxies beyond 24,000 km/s** (CMB frame, about 330 Mpc) are dropped. That is the limit of the Tully group catalog, and past it the survey is a thin scatter of outliers.
- **6 galaxies** are dropped as too near to place (step 4).
- **43,066 galaxies remain.**

### 2. Velocity frame

The catalog's `cz` is heliocentric. Two other frames are computed:

- **Local Sheet frame** (Tully et al. 2008, *ApJ* 676, 184): removes the Sun's motion of 318.2 km/s toward Galactic (l, b) = (94.7°, −1.4°). These numbers are a least-squares fit to the Tully (2015) catalog's own heliocentric and Local Sheet columns, which they reproduce to 0.3 km/s. The catalog's Local Sheet column itself is *not* used because it contains corrupt values (for example one Virgo member listed at 64,997 km/s).
- **CMB frame:** removes the Sun's motion of 371 km/s toward (264.14°, +48.26°) (Fixsen et al. 1996, *ApJ* 473, 576), then applies the small cosmological correction of Tully et al. (2013) with Ω<sub>m</sub> = 0.27, Ω<sub>Λ</sub> = 0.73 so that velocity stays proportional to distance (+1.7% at 10,000 km/s). Where the Tully catalog has the galaxy (42,978 of them, matched by position within 10″) its `Vcmba` column is used directly; for the rest the same calculation is done here. The two agree with a median difference of 0.2 km/s.

**Which frame is used: a blend.** Nearby galaxies share most of our own 630 km/s motion relative to the CMB, so the Local Sheet frame gives them better distances; far away that shared motion is gone and the CMB frame is correct. The script uses the Local Sheet velocity below 1,500 km/s (about 20 Mpc), the CMB velocity above 4,500 km/s (about 60 Mpc), and a smooth blend between. This blend is this project's choice, not a published prescription. The check that motivated it: in the pure CMB frame NGC 7331 lands at 6.7 Mpc and NGC 7217 at 8.6 Mpc, against measured distances of about 14 and 17 Mpc; the Local Sheet frame gives 15 and 17 Mpc.

### 3. Hubble law

Distance = velocity / H<sub>0</sub>, with **H<sub>0</sub> = 73 km/s/Mpc**. This matches local distance-ladder measurements and is the value the Karachentsev catalog uses for its own Hubble distances. Changing H<sub>0</sub> rescales the whole map and nothing else.

Redshift distances are uncertain by roughly 10–20% for an individual galaxy, more for nearby ones, because galaxies have motions of their own on top of the cosmic expansion. The interface says so in every info panel.

### 4. Nearby galaxies, where the Hubble law fails

Andromeda has `cz` = −300 km/s; the Hubble law would put it behind us. Handling:

- **137 galaxies** are matched to the Karachentsev catalog and given its **measured distance** (tip of the red giant branch, Cepheids, surface-brightness fluctuations, Tully–Fisher and so on). A match needs the positions to agree (within 30″, or within 20% of the galaxy's angular diameter for large ones), the velocities to agree within 150 km/s, and the distance to be at most 11 Mpc, the catalog's Local Volume limit. Karachentsev entries whose "distance" is itself a Hubble-law estimate (methods `h`, `h'`) are not used.
- If at least half the members of a Tully group have measured distances, the remaining members are placed at their median (3 more galaxies, shown in the interface as "membership of a group with measured distances").
- A galaxy with no measured distance whose group velocity is under **200 km/s** in the Local Sheet frame is **dropped** (6 galaxies). Four are faint objects with negative redshifts near the Galactic plane, likely misidentified; two have a redshift in 2MRS that disagrees wildly with Tully's.
- Members of the Virgo cluster with negative redshifts need no special treatment: they take the cluster's distance (next step).

Result: the nearest galaxy in the map is Messier 32 at 0.49 Mpc, and no galaxy has a negative or zero distance. The Magellanic Clouds are not in 2MRS.

### 5. Fingers of God

Galaxies in a cluster orbit at up to ~1,000 km/s, which the Hubble law misreads as a spread in distance of over 10 Mpc: each cluster becomes a streak pointing at us. Using the Tully group catalog:

- Every group gets **one distance**, from the mean CMB velocity and the median Local Sheet velocity of its members, blended as in step 2.
- Members are then spread in depth by their own velocity offset from the group mean, **scaled down so the group is as deep as it is wide on the sky**. So clusters come out roughly round. The depth ordering of galaxies inside a cluster is therefore *not* real; only the cluster's position and width are.

Galaxies not in the Tully catalog (90 of those kept) are treated as groups of one.

### 6. Coordinates

Positions are **supergalactic Cartesian (SGX, SGY, SGZ) in megaparsecs with the Milky Way at the origin**, converted from Galactic coordinates with astropy (de Vaucouleurs' supergalactic system: north pole at l = 47.37°, b = +6.32°). The interface shows millions of light-years, at 1 Mpc = 3.2616 Mly.

### Spot checks

| Galaxy | In this map | Accepted |
|---|---|---|
| Messier 31 (Andromeda) | 2.5 Mly (measured, Cepheids) | 2.5 Mly |
| Messier 81 | 11.8 Mly (measured, Cepheids) | 11.8 Mly |
| Centaurus A (NGC 5128) | 12.2 Mly (measured, TRGB) | 12–13 Mly |
| Messier 87 (Virgo) | 47 Mly (redshift) | 54 Mly |
| NGC 1399 (Fornax) | 57 Mly (redshift) | 62–65 Mly |
| NGC 1275 (Perseus) | 236 Mly (redshift) | 230–240 Mly |
| NGC 4889 (Coma) | 325 Mly (redshift) | 310–330 Mly |

Virgo comes out about 13% too near. That is the known effect of our own infall toward Virgo and the honest limit of a redshift distance.

## Per-galaxy values

- **Absolute K magnitude** = `Ktmag` − 5 log<sub>10</sub>(distance in Mpc) − 25. `Ktmag` is already corrected for Milky Way dust. No k-correction (under 0.2 mag at this depth). It drives point size and brightness only.
- **Morphology class** (the "Galaxy type" colors). The 2MRS type code begins with a T-type number, which is reduced to five classes: elliptical (T = −7 to −4; 5,471 galaxies), lenticular (−3 to 0; 6,672), spiral (1 to 9, and 20; 13,172), irregular or peculiar (10 to 16; 349), and not classified (17,402, mostly code 98, "never visually examined"). The unclassified 40% are disproportionately faint and distant, so this view is not a fair census. The info panel shows the full type in words.
- **Luminosity** (the "Luminosity" colors) is the absolute K magnitude above. Because the survey is limited by apparent brightness, only luminous galaxies are seen far away; the outer map looks uniformly "giant" for that reason, and the menu text says so.
- **Density (color).** For each galaxy, the distance to its 8th nearest neighbor gives a number density. Because the survey only sees luminous galaxies far away, raw density falls steadily with distance. So each galaxy's density is divided by the **median density of galaxies at the same distance from us** (a running median over 600 galaxies either side in distance order). The stored value is the log<sub>10</sub> of that ratio: 0 is typical for that distance, +1 is ten times denser. A rich cluster reads as dense whether it is near or far. Caveats: densities are biased low next to the zone of avoidance and at the outer edge, where part of each neighborhood is unobserved; and within a few Mpc of us the "typical" value rests on few galaxies.

## The flow lines

Made by `tools/build_flows.py`, which tests its input and the files it writes and fails if any test does not pass.

**Source.** The predicted peculiar-velocity field published with the density field above: Carrick et al. 2015, file `twompp_velocity.npy` (v1.0) from https://cosmicflows.iap.fr/download/. A 3 × 257³ grid, Galactic Cartesian components in km/s, in the CMB frame.

**What it is.** For each point, the velocity matter there is *predicted* to have on top of the cosmic expansion, computed from the density field with linear gravity theory (β\* = 0.43). It includes, as published, a uniform 159 km/s external flow from structures beyond the surveyed volume. **It is a model prediction, not a measurement of individual galaxies.** The paper's evidence that it is a good one is its agreement with measured peculiar velocities.

**What a flow line is.** A streamline: the curve that follows the field's direction at every point. It shows the pattern of the flow today. It is **not a trajectory**: at a few hundred km/s a galaxy covers about 1 Mpc per three billion years, so it could not travel the length of a line in the age of the universe, and the field itself changes over that time. The interface text says this.

**How the lines are made.** Starts on a jittered 26 Mpc grid inside a 215 Mpc sphere (2,311 lines). Each is traced downstream in 1.5 Mpc steps (midpoint method) until the predicted speed falls below 40 km/s, the line would turn by more than 20° in one step (where opposing flows meet), or it leaves the sphere. Every second point is kept. Vectors are rotated to supergalactic axes with the same matrix as everything else; positions are scaled from Mpc/h to Mpc.

**The animation.** Pulses of light move along each line in the flow direction. Their rate follows the predicted speed (they are spaced evenly in travel time), so they visibly run faster where the flow is faster, and they are colored by predicted speed on a ramp from magenta (100 km/s) through red and orange to yellow (750 km/s and above), shown in the legend. The motion is sped up by a factor of order 10¹⁶; only direction and relative speed are meaningful.

**Tests** (build of 2026-10-12):

| Test | Result |
|---|---|
| File layout. Linear theory requires div **v** = −β H₀ δ, which ties the velocity file to the density file. | Read as `[component, x, y, z]` the correlation is 0.999; the best of the five alternatives is 0.53. The fitted slope is 42.1 km/s per Mpc/h against the theoretical 43. |
| Our own motion. The field at the origin is the predicted motion of the Local Group. | 706 km/s toward (l, b) = (276.5°, 34.8°). Measured from the CMB dipole: 627 ± 22 km/s toward (276°, 30°) (Kogut et al. 1993). The directions are 4.8° apart; the predicted speed is 13% high. |
| Shipped lines follow the field. | Median angle between each stored segment and the field at its midpoint 0.1°; 99% within 7.5°. |
| Lines run toward denser regions. | Density contrast is −0.05 (median) where lines start and +5.4 where they end; 94% end somewhere denser than they began. |

Where the lines end, counted within 20 Mpc of each label: Perseus–Pisces, Shapley, Hercules, Norma (the Great Attractor), Centaurus and Coma collect nearly all of them. None end at Virgo, Hydra or Fornax: in this model those flow on toward Norma and Centaurus, which is the picture of the Laniakea basin in Tully et al. 2014.

**The extra lines at the Great Attractor.** A second, denser set of 2,185 lines starts on a 13 Mpc grid within 105 Mpc of the Norma cluster label. They are flagged in the file and hidden except at the tour's Great Attractor stop, which also brightens the flow lines and raises the bloom. This is emphasis for storytelling: the number and brightness of lines drawn somewhere is a display choice and says nothing about how much matter flows there. The tallies above use the regular set only.

**Known limits.**

- Linear theory underestimates speeds near clusters and cannot represent orbits inside them. Lines are stopped before they get there.
- The reconstruction is constrained by data only to 171 Mpc over much of the sky. Lines are drawn to 215 Mpc; the outer parts are less certain. 21% of lines leave through the edge of the sphere, so flows across the boundary (for example toward Shapley) are cut off there.
- The velocity is not masked in the zone of avoidance. The gravity there is real, but part of it comes from the cloned galaxies described above.
- Positions are stored as 16-bit integers (6.6 kpc steps), far finer than the field's resolution.

## Tour highlights

During the tour a faint bubble marks the subject of each stop. The bubbles guide the eye; they are not measured boundaries. Their sizes: Local Group 1.5 Mpc; Virgo 3.5 Mpc; Local Void 15 Mpc (the largest sphere around the void's deepest point holding fewer than 25 of this map's galaxies); Great Attractor 9 Mpc; and for the Perseus–Pisces filament a bubble 42 Mpc long and 16 Mpc wide running from the Perseus cluster to Abell 262. A void's bubble never looks completely empty on screen, because galaxies in front of and behind it are seen through it.

## Galaxy shapes (the "Galaxy type" color mode)

When zoomed in, each galaxy in this mode gets a small 3D shape for its morphology class: a flattened ball for ellipticals, a thick lens for lenticulars, a thin disk with a bulge and two painted spiral arms for spirals, a lumpy blob for irregulars, and a plain sphere where the type is unknown. These are **illustrations of the class, not models of the galaxy**:

- **Orientation is random** (fixed per galaxy, so it does not change between visits). The catalog's axis ratio could constrain the tilt but not its direction, and it is not used.
- **Size is exaggerated**: a typical galaxy's shape has a radius of 0.11 Mpc, several times its true extent, and scales weakly with luminosity.
- **Every spiral gets the same two-armed pattern**, whatever its real arm structure or bar.

The menu text for this mode says "sizes exaggerated, tilts random". The shapes are generated in `src/galaxyShapes.js`; no model files are involved.

## The links

**The links are computed, not observed.** They are a visual aid for seeing filaments.

- Start from the minimum spanning tree of the galaxies (searched among each galaxy's 12 nearest neighbors): the shortest set of lines joining everything without loops. It naturally runs along filaments.
- Cut every line longer than **4 × the typical nearest-neighbor spacing at that distance from us** (running median, as for density), so the limit grows as the sampling thins. Also cut any line longer than **10 Mpc**: in the outskirts neighbors are so far apart that a line between them means nothing.
- Add a line from each galaxy to its nearest neighbor when that is closer than the typical spacing, which fills in groups.

Result: 30,748 links, median length 1.3 Mpc; 6,953 galaxies have no link. The parameters are at the top of the script and were tuned by eye. A plain "join each galaxy to its k nearest neighbors" rule was tried first and rejected: its links stay inside groups as little triangles and do not bridge along filaments.

## Names

The 2MRS name column holds a usable name for about 40% of galaxies. Others hold only a coordinate string, including famous galaxies such as NGC 4889 and Messier 101. So:

1. If the 2MRS name is a real name it is reformatted (`MESSIER_031` → Messier 31, `NGC_0253` → NGC 253).
2. Galaxies within 15″ of an OpenNGC galaxy get its NGC/IC number if they had no name, its Messier number as the main name if it has one, and its popular names as "also known as".
3. Anything still unnamed (24,666 galaxies) is shown by its 2MASS designation.

The recession velocity in the info panel is the 2MRS heliocentric `cz`. For about 2,000 galaxies the Tully catalog used a revised velocity differing by more than 100 km/s, and the position follows Tully's.

## Landmark labels

Positions are not from memory. For each cluster, the sky position and heliocentric redshift were taken from SIMBAD on 2026-10-12 and passed through the same frame correction and Hubble law as the galaxies, so the label sits on that cluster's galaxies in this map. Supercluster labels are anchored on their dominant cluster.

| Label | Anchored on | RA, Dec (J2000, deg) | z | Redshift reference | Position in map (SGX, SGY, SGZ, Mpc) |
|---|---|---|---|---|---|
| Milky Way | origin | – | – | – | 0, 0, 0 |
| Virgo Cluster | Virgo Cluster | 187.699, +12.385 | 0.0038 | 1998A&A...338..813W | −3.2, 14.0, −0.6 |
| Fornax Cluster | ACO S 373 | 54.623, −35.452 | 0.0050 | 2021A&A...652A..12K | −1.8, −13.7, −12.5 |
| Coma Cluster | ACO 1656 | 194.935, +27.912 | 0.0234 | 2016ApJ...819...63R | 0.6, 100.6, 14.7 |
| Perseus–Pisces Supercluster | Perseus Cluster, ACO 426 | 49.948, +41.515 | 0.01836 | 2019NatAs...3..844Y | 70.4, −15.1, −18.3 |
| Hydra Cluster | ACO 1060 | 159.150, −27.518 | 0.0129 | 2022A&A...658A..59X | −33.8, 29.0, −34.3 |
| Centaurus Cluster | ACO 3526 | 192.205, −41.305 | 0.0114 | 2022A&A...658A..59X | −42.9, 18.7, −9.5 |
| Norma Cluster · Great Attractor | ACO 3627 | 243.594, −60.869 | 0.01628 | 1996Natur.379..519K | −67.7, −9.5, 8.4 |
| Shapley Concentration | ACO 3558 | 202.014, −31.527 | 0.0474 | 2022A&A...658A..59X | −176.4, 106.4, −4.9 |
| Hercules Supercluster | Hercules Cluster, ACO 2151 | 241.313, +17.749 | 0.0352 | 2022A&A...658A..59X | −29.1, 93.1, 113.7 |
| Local Void | deepest minimum "Lacerta−2.4": SG (+1650, −700, +1650) km/s | – | – | 2019ApJ...880...24T | 22.6, −9.6, 22.6 |
| Hercules Void | deepest minimum "Hercules−6.5": SG (−1200, +4000, +5000) km/s | – | – | 2019ApJ...880...24T | −16.4, 54.8, 68.5 |
| Sculptor Void | deepest minimum "Reticulum−2.6": SG (−1200, −1700, −1700) km/s | – | – | 2019ApJ...880...24T | −16.4, −23.3, −23.3 |
| Eridanus Void | deepest minimum "Puppis−6.2": SG (−3100, −2100, −5000) km/s | – | – | 2019ApJ...880...24T | −42.5, −28.8, −68.5 |

**Voids.** The four voids are the ones named in Tully et al. 2019, *ApJ* 880, 24. Each label is placed at the deepest density minimum that paper's Table 1 lists for that void, converted from km/s by dividing by H<sub>0</sub>. Two independent checks that they landed in empty space: the build stops if more than 12 of our galaxies lie within 8 Mpc of a void label (the counts are 0, 0, 1 and 0), and the matter-density field reads 0.10 to 0.17 times the average at all four.

**Groups.** Every label belongs to one of three groups that the interface can switch on and off: clusters (6 hand-picked and 19 from the Abell catalog), superclusters (Perseus–Pisces, Shapley, Hercules) and voids (4). The Milky Way marker is shown with any of them.

Notes:

- The suggested "Hydra–Centaurus" label is split into its two clusters, since each is a distinct concentration in the data and a midpoint label would float between them. That makes eleven labels.
- None of the suggested landmarks falls outside the data. Shapley (206 Mpc) and Hercules (150 Mpc) are in the sparse outer part, where only the brightest galaxies are seen.
- Void labels sit in empty space on purpose.
- The script prints how many galaxies lie near each label as a check against coordinate errors.

## The matter-density layer

Made by `tools/build_matter.py`, which tests the file it writes and fails if any test does not pass.

**Source.** Carrick, J., Turnbull, S. J., Lavaux, G. & Hudson, M. J. 2015, *MNRAS* 450, 317, "Cosmological parameters from the comparison of peculiar velocities with predictions from the 2M++ density field". File `twompp_density.npy` from https://cosmicflows.iap.fr/download/ (v1.0). The site and paper state no license; the README asks for the paper to be cited, which the about text does. The underlying galaxy catalog is 2M++ (Lavaux & Hudson 2011, *MNRAS* 416, 2840).

**What it is.** A 257³ grid of δ<sub>g</sub>\*: the luminosity-weighted galaxy density contrast, (density − mean) / mean, normalized to the clustering strength of a typical (L\*) galaxy, with redshift distortions removed, smoothed with a 4 Mpc/h (5.5 Mpc, 18 Mly) Gaussian.

**What it is not.** It is not a measurement of dark matter. It estimates where the total matter is *if galaxy light traces mass*. The paper's support for that assumption is that the galaxy motions predicted from this field agree with independently measured ones. Strictly, the matter contrast is δ<sub>g</sub>\* divided by a bias factor of about 1.2 (from the paper's β\* = 0.43), and that linear relation does not hold in cluster cores. The values are shipped unchanged, no bias correction is applied, and the interface describes the layer as "estimated matter density, reconstructed from where galaxies are and how they move".

**Transformations.**

1. *Axis order.* The README says X runs fastest in the file, the download page says Z. Decided by test: sampled at our galaxies' positions, the ordering `grid[x, y, z]` correlates at 0.73 with our per-galaxy density and the five alternatives at under 0.10. The build fails if this is ever not unambiguous.
2. *Resampling* from Galactic to supergalactic axes and from Mpc/h to Mpc (× 100/73), onto a 160³ grid of 3.4 Mpc cells, by trilinear interpolation. The rotation matrix comes from astropy, the same convention as the galaxies, so the browser applies no rotation.
3. *Clipping* to between 0.1 and 15 times the average density. The ceiling is just above the peaks of the well-sampled interior (Norma 13.9, Perseus 13.3, Coma 12.9); larger values occur only as shot noise in the sparse outer shell. 0.002% of valid cells are clipped.
4. *Encoding* as log<sub>10</sub>(density / average) in one byte (steps of 0.0085 dex, 2%).

**Where nothing is drawn.** A second byte per cell holds "validity", which multiplies the glow.

- *Not sampled.* The source is exactly zero where the survey does not reach (beyond 125 Mpc/h in the part of the sky covered only by 2MRS, beyond 200 Mpc/h elsewhere). Those cells have validity 0, so no-data is never shown as average density. 68% of the cube (including its corners) is no-data.
- *Edges.* Validity rises from 0 to 1 over 12 Mpc inside any no-data boundary, because the smoothing has mixed real data with empty padding there.
- *Zone of avoidance.* 2M++ fills the band hidden by the Milky Way (|b| < 10° within 30° of the Galactic center, |b| < 5° elsewhere) with clones of the galaxies just outside it. Cells deeper inside that band than one smoothing length are interpolation, not data, and have validity 0; validity rises to 1 at the band's edge. So the layer shows the same empty wedge as the galaxy map. Set `ZOA_VALIDITY` in the script to draw it dimly instead.

**Tests run on the shipped file** (build of 2026-10-12):

| Test | Result |
|---|---|
| Correlation with our per-galaxy density | 0.76 over 36,835 galaxies; 86% of galaxies sit in overdense cells |
| Virgo, Coma, Perseus, Hydra, Centaurus, Norma | 7.1 to 13.1 × average at our labels; nearest density peak 0.7 to 4.2 Mpc away |
| Local Void | 0.10 × average |
| Shipped against original at 1,006 points | median difference 2% (0.008 dex) |
| No-data | validity is exactly 0 outside the survey sphere and in every unsampled cell |

The browser reads the same values: `cosmic.matter.sample(x, y, z)` in the console uses the shader's own texture mapping and returns, for example, 7.99 × average at the Virgo label, identical to the Python test.

**How it is drawn.** The glow switches on at 2.2 times the average density and reaches full strength and its lightest color at 12 times; both numbers are in `src/config.js` and are printed on the legend. Brightness and color only ever increase with density. The sharp switch-on is a display choice that gives the glow a visible outline: the outline is the 2.2× contour of a smoothed field, not the edge of an object.

**"About five-sixths of this matter is dark."** From the Planck 2018 results (Planck Collaboration VI, 2020, *A&A* 641, A6, Table 2): Ω<sub>c</sub>h² = 0.120 and Ω<sub>b</sub>h² = 0.0224, so dark matter is 0.120 / 0.1424 = 84% of all matter.

**Known limits.**

- Cluster peaks read 4 to 8% low in the shipped grid (worst single point 14%), because reading between 3.4 Mpc cells flattens sharp peaks. This is smaller than the reconstruction's own uncertainty. The test thresholds sit just above these measured values so that a later change cannot make it worse unnoticed.
- The field covers the inner 274 Mpc, and less (171 Mpc) over much of the sky; the galaxies extend to 329 Mpc.
- 2M++ and this project's map both place galaxies by redshift, which is why they line up. Both share the errors of redshift distances.
- The glow is a line-of-sight sum drawn additively, faded with distance from the camera like the links. Its brightness at a pixel is not a density reading; the density is what `sample()` returns.

### Additional cluster labels (Abell catalog)

Nineteen smaller labels of the form "Abell 262" come from Abell, G. O., Corwin, H. G. & Olowin, R. P. 1989, *ApJS* 70, 1 (VizieR `VII/110A`, tables 3 and 4), using the catalog's position and redshift (the northern redshifts are from Struble & Rood 1987). They are chosen by rule in `tools/build_data.py`, not by hand:

1. Take every Abell cluster with a redshift inside the map (315) and place it with the same redshift pipeline as the galaxies.
2. Keep it only if at least 15 of *our* galaxies lie within 4 Mpc of that point. This is the check that the label sits on a real concentration here; 27 pass. Many catalog redshifts are old and some clusters miss.
3. Going from the richest down, skip any within 12 Mpc of a label already placed (so Abell 426, 1656, 1060, 3526, 3627 and others that already carry a hand-picked name are not repeated), up to 40.

Coverage is uneven: most southern Abell clusters have no redshift in this catalog and cannot be placed. The labels carry catalog numbers. SIMBAD's identifier lists were checked (2026-10-12) for a common name for each of the 19; it lists one for only Abell 3742, the Indus Cluster, which is labeled by that name.

## Output files

All in `public/data/2mrs/`, about 3.1 MB in total (about 1.5 MB when the server compresses them).

| File | Contents |
|---|---|
| `meta.json` | Counts, file names, the parameters used. |
| `positions.f32` | Float32 × 3 per galaxy: SGX, SGY, SGZ in Mpc. |
| `absmag.f32` | Float32 per galaxy: absolute K magnitude. |
| `density.f32` | Float32 per galaxy: log<sub>10</sub> overdensity. |
| `links.u16` | Uint16 × 2 per link: indices of the two galaxies. |
| `morph.u8` | Uint8 per galaxy: morphology class 0–4, in the order listed above. |
| `landmarks.json` | The label positions above. |
| `details.json` | Names, designations, velocities, types, distance methods. Fetched in the background after the scene appears. |
| `../matter/volume.rg8` | 160³ cells × 2 bytes (density, validity), x fastest. 8 MB raw, 1.9 MB compressed. Fetched only when the matter layer is switched on. |
| `../matter/meta.json` | Grid size, extent and the byte encoding. |
| `../flows/points.i16` | Int16 × 5 per point: x, y, z, travel time, speed. 657 kB. Fetched only when Flows is switched on. |
| `../flows/lengths.u16` | Uint16 per line: its number of points. |
| `../flows/meta.json` | Scales for decoding, line count, and the predicted Local Group motion. |

Binary files are little-endian. Galaxy order is the same in every file.
