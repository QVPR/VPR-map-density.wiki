Supplementary material of the paper [Automatic Map Density Selection for Locally-Performant Visual Place Recognition](https://arxiv.org/abs/2602.21473).
It covers five topics:

- results at low targets;
- a comparison of the two Local Recall@1 estimators, the lookup and the learned predictor;
- ablations of the predictor's features and regularisation strength;
- a comparison of view-change and uniform-distance reference sampling;
- maps of the references our selectors keep.

**Contents**

- [S1. Low targets](#s1-low-targets)
- [S2. Local Recall@1 estimator: lookup and predictor](#s2-local-recall1-estimator-lookup-and-predictor)
  - [Ablation on predictor features](#ablation-on-predictor-features)
  - [Ablation on regularisation strength](#ablation-on-regularisation-strength)
- [S3. Reference sampling: view change and uniform distance](#s3-reference-sampling-view-change-and-uniform-distance)
  - [Fixed maps](#fixed-maps)
  - [Segments with a turn](#segments-with-a-turn)
  - [With our constant selector](#with-our-constant-selector)
- [S4. Sampling maps](#s4-sampling-maps)

**Terms used in the tables**

- **Target pair:** a target Local Recall@1 and a target Recall Achievement Rate (RAR). The RAR is the fraction of
  route segments whose Local Recall@1 reaches the target.
- **Success:** the number of target pairs met, out of the pairs in the row. A pair is met when the RAR on the unseen
  query traverse reaches the target RAR, allowing 0.005 for rounding. When no uniform density reaches the target RAR at
  any subsampling factor k, the pair is met by the best RAR over all uniform densities, with the same allowance.
- **Map size:** the mean number of stored references, in % of the full map (k = 1).

## S1. Low targets

| Dataset | VPR method | Map size (%) | Constant (ours) | Variable (ours) | Full map (k = 1), more storage |
|:--|:--|--:|:-:|:-:|:-:|
| Nordland | MixVPR | 18.8 | **15/15** | 12/15 | 15/15 |
|  | CosPlace | 18.2 | **14/15** | 12/15 | 15/15 |
|  | MegaLoc | 12.7 | **15/15** | 12/15 | 15/15 |
|  | SALAD | 11.4 | **15/15** | 13/15 | 15/15 |
|  | **All** | 15.3 | **59/60** | 49/60 | 60/60 |
| Oxford RobotCar | MixVPR | 3.6 | **15/15** | **15/15** | 15/15 |
|  | CosPlace | 8.7 | **15/15** | **15/15** | 15/15 |
|  | MegaLoc | 3.4 | **15/15** | **15/15** | 15/15 |
|  | SALAD | 3.4 | **15/15** | **15/15** | 15/15 |
|  | **All** | 4.7 | **60/60** | **60/60** | 60/60 |
| **Both datasets** |  | 10.0 | **119/120** | 109/120 | 120/120 |

*Table S1. Target pairs met at low target Local Recall@1, out of the pairs in each row.*

- **Targets:** Local Recall@1 takes values in {0.2, 0.4, 0.6} and RAR in {0.2, 0.4, 0.6, 0.8, 1}. This gives 15
  pairs per VPR method, 60 per dataset and 120 over both datasets. One pair cannot be reached by any uniform density.
- **Same map size:** for each pair, our variable selector is given the map size chosen by our constant selector.
- **Full map:** it stores ten times as many references as our constant selector, so it is not marked.
- **Bold:** the most pairs met at the same map size.

Targets below 0.8 are left out of Table I and Fig. 3 of the paper. They still suit applications in which VPR only
needs to be well above chance, for example:

- proposing candidates for sequence matching;
- geometric verification;
- fusion with odometry.

Chance is below 1.5% on both datasets: a random reference lies within the ground-truth tolerance τ with probability
≈ 2τ/L, where L is the route length.

There are 120 target pairs: Local Recall@1 targets of 0.2–0.6, each with RAR targets of 0.2–1.

- Our constant selector meets 119 of the 120 pairs with 10.0% of the references. That map is ten times smaller than
  the full map, which meets all 120.
- At the same map size, our variable selector meets 109 pairs. All 11 of its misses are on Nordland.

## S2. Local Recall@1 estimator: lookup and predictor

| Dataset | VPR method | Constant, lookup: Success | Map size (%) | Constant, predictor: Success | Map size (%) | Variable, lookup: Success | Map size (%) | Variable, predictor: Success | Map size (%) |
|:--|:--|:-:|--:|:-:|--:|:-:|--:|:-:|--:|
| Nordland | MixVPR | **25/25** | 87.0 | **25/25** | 83.7 | **12/25** | 74.3 | **12/25** | 75.8 |
|  | CosPlace | **25/25** | 100.0 | **25/25** | 100.0 | **4/25** | 82.1 | 3/25 | 86.8 |
|  | MegaLoc | **25/25** | 56.3 | **25/25** | 52.4 | **19/25** | 35.4 | 16/25 | 30.8 |
|  | SALAD | **25/25** | 62.3 | **25/25** | 63.8 | **16/25** | 36.4 | 14/25 | 34.4 |
|  | **All** | **100/100** | 76.4 | **100/100** | 75.0 | **51/100** | 57.1 | 45/100 | 56.9 |
| Oxford RobotCar | MixVPR | **25/25** | 21.1 | 24/25 | 14.7 | **19/25** | 8.8 | 17/25 | 8.3 |
|  | CosPlace | **24/25** | 20.0 | **24/25** | 20.2 | 10/25 | 7.1 | **13/25** | 9.5 |
|  | MegaLoc | **24/25** | 13.6 | 23/25 | 12.2 | **23/25** | 5.6 | 20/25 | 5.0 |
|  | SALAD | **24/25** | 6.6 | 22/25 | 12.3 | **22/25** | 5.4 | 19/25 | 4.9 |
|  | **All** | **97/100** | 15.3 | 93/100 | 14.9 | **74/100** | 6.7 | 69/100 | 6.9 |
| **Both datasets** |  | **197/200** | 45.9 | 193/200 | 44.9 | **125/200** | 31.9 | 114/200 | 31.9 |

*Table S2. Target pairs met by each selector with each estimator, out of the pairs in each row.*

- **Targets:** Local Recall@1 and RAR each take values in {0.8, 0.85, 0.9, 0.95, 1}. This gives 25 pairs per VPR
  method, 100 per dataset and 200 over both datasets. 47 pairs cannot be reached by any uniform density.
- **Lookup:** the selector uses the measured Ref1-to-Ref2 Local Recall@1 of each segment as its estimate.
- **Predictor:** the selector uses the Ridge-regression predictor (Section III-E of the paper).
- **Map size:** each selector and estimator chooses its own map size.
- **Bold:** the estimator that meets more pairs, per selection policy.

Any estimator that maps reference-to-reference matches to per-segment estimates can drive either selector. Here we
compare the lookup, used throughout the paper, with the Ridge predictor.

The two perform comparably:

- With the constant selector, the lookup meets 197 of the 200 pairs with 45.9% of the references, and the predictor
  meets 193 with 44.9%.
- With the variable selector, they meet 125 and 114 pairs, each with 31.9% of the references.

Thus, the useful signal lies in the reference-to-reference matching, not in how it is turned into an estimate.

- **Why the lookup:** it is non-parametric and trivial to implement, so the paper uses it throughout.
- **Why keep the predictor:** beyond assigning frames to segments, its features do not use the positions of the Ref2
  frames. A fitted predictor could therefore score traverses without accurate positions, where Local Recall@1 cannot
  be measured.

### Ablation on predictor features

| Features | Nordland: Success | Map size (%) | Oxford RobotCar: Success | Map size (%) | All: Success | Map size (%) |
|:--|:-:|--:|:-:|--:|:-:|--:|
| JR only | 99/100 | 74.3 | 84/100 | 9.1 | 183/200 | 41.7 |
| FO only | 87/100 | 61.2 | 87/100 | 8.2 | 174/200 | 34.7 |
| LC only | 74/100 | 58.3 | 62/100 | 8.9 | 136/200 | 33.6 |
| TR only | 81/100 | 57.4 | 88/100 | 27.7 | 169/200 | 42.6 |
| All but JR | 95/100 | 67.0 | 87/100 | 9.3 | 182/200 | 38.2 |
| All but FO | 100/100 | 74.9 | 89/100 | 14.0 | 189/200 | 44.5 |
| All but LC | 100/100 | 75.3 | 88/100 | 9.7 | 188/200 | 42.5 |
| All but TR | 100/100 | 74.9 | 91/100 | 10.9 | 191/200 | 42.9 |
| **All four** | 100/100 | 75.0 | 93/100 | 14.9 | 193/200 | 44.9 |

*Table S3. Feature ablation of the Local Recall@1 predictor, with the constant selector.*

- **Pairs:** 25 target pairs per VPR method and dataset. Success and Map size are defined as in Table S2.
- **Features:**
  - **JR** (Jump Rate): the fraction of consecutive retrievals more than τ apart.
  - **FO** (Fraction Outside the main cluster): the fraction of retrievals outside the most frequent bin of one
    segment length and its two neighbours.
  - **LC** (Largest Cluster fraction): the fraction of retrievals in the largest cluster.
  - **TR** (Turn Rate): the fraction of non-zero second-order differences of the retrievals.

Table S3 evaluates each predictor feature alone, and leaves each one out in turn.

- **All four features** together meet the most pairs: 193 of 200 with 44.9% of the references.
- **Jump Rate** carries the most information.
  - Alone, it meets 183 pairs.
  - Leaving it out causes the largest drop, to 182.
  - It is the only feature whose removal costs pairs on Nordland (95 of 100).
- **Largest Cluster Fraction** is the weakest alone, with 136 pairs, mainly because of Oxford RobotCar (62 of 100).
- **The other three features:** leaving out any one of them costs two to five pairs, all on Oxford RobotCar.

### Ablation on regularisation strength

![Success rate against the regularisation strength](images/ablation_lambda.png)

*Figure S1. Success rate of our constant selector, with the predictor, against the Ridge regularisation strength λ,
per VPR method and dataset. The default, λ = 0.01, is used in all other experiments.*

Figure S1 shows the effect of the Ridge regularisation strength λ on the constant selector. A larger λ shrinks the
coefficients more, while a small λ approaches unregularised linear regression.

- **λ ≤ 0.1:** performance is stable, with a mean success rate of 94.5% to 96.5% across VPR methods and datasets.
- **Larger λ:** success decreases to 90.0% at λ = 1 and to 55.5% at λ = 1000. Stronger regularisation increasingly
  underfits the relationship at the segment level.

We use λ = 0.01.

## S3. Reference sampling: view change and uniform distance

The paper spreads the references half by distance and half by view change, which places more of them at turns
(Section III-A). Here we compare this with references spaced uniformly by distance. Both keep the same number of
references at each subsampling factor k, so any difference comes from where the references are placed.

**In short:** at the same map size, spreading the references by view change lets more segments meet the target, mainly
because it covers turns better. The gap grows as the map becomes sparser, which is where choosing the map density
matters most.

### Fixed maps

| Dataset | k | Map size (%) | Target 0.9: View change | Target 0.9: Uniform distance | Target 1: View change | Target 1: Uniform distance |
|:--|--:|--:|--:|--:|--:|--:|
| Nordland | 2 | 50.0 | **91.0** | 90.1 | **44.4** | 41.5 |
|  | 3 | 33.3 | **85.6** | 84.4 | **29.3** | 27.3 |
|  | 4 | 25.0 | **77.3** | 73.2 | **13.5** | 9.0 |
|  | 5 | 20.0 | **68.0** | 62.4 | **6.3** | 2.7 |
|  | 10 | 10.0 | **16.9** | 12.8 | **0.0** | **0.0** |
| Oxford RobotCar | 5 | 20.0 | **99.7** | 99.4 | **98.4** | 97.1 |
|  | 10 | 10.0 | **100.0** | 97.1 | **96.2** | 91.3 |
|  | 15 | 6.7 | **99.0** | 96.8 | **95.2** | 87.8 |
|  | 20 | 5.0 | **97.4** | 89.4 | **87.5** | 78.2 |
|  | 25 | 4.0 | **92.9** | 87.8 | **76.6** | 73.1 |
|  | 30 | 3.3 | **85.9** | 82.1 | 62.8 | **69.6** |

*Table S4. RAR (%) of the fixed maps on the whole route, over the four VPR methods, at a target Local Recall@1 of 0.9
and of 1.*

- **Map size:** in % of the full map (k = 1).
- **Factors shown:** k = 1 is left out, as it is the same map for both samplings. On Oxford RobotCar, the factors
  span the map sizes our constant selector picks, 7–21% of the full map (Table I of the paper). On Nordland, it picks
  denser maps, 56–100% of the full map, and the factors shown continue to sparser maps.
- **Bold:** the higher RAR of the two samplings.

At the same number of references, view-change sampling gives an RAR at least as high in every case but one:

- **Oxford RobotCar:** at k = 20, 97.4% of the segments reach a Local Recall@1 of 0.9, against 89.4% with uniform
  distance. At a target of 1, the RAR is 87.5% against 78.2%.
- **Nordland:** the gain is smaller, as the railway has no sharp turns, but it holds at every k. At k = 5 and a target
  of 0.9, the RAR is 68.0% against 62.4%.

The gain grows as the map becomes sparser. In dense maps, nearly every segment meets the target however the references
are placed, as on Oxford RobotCar at k = 5. At the sparsest factor, k = 30 on Oxford RobotCar, uniform distance
reaches a target of 1 in more segments (69.6% against 62.8%). Moving references to the turns leaves fewer on the
straight segments, which then begin to miss the strictest target (Table S5).

### Segments with a turn

| k | View change (ours): turn | View change (ours): other | Uniform distance: turn | Uniform distance: other |
|--:|--:|--:|--:|--:|
| 5 | 100.0 | 99.9 | 99.5 | 99.9 |
| 10 | 100.0 | 99.8 | 98.0 | 99.7 |
| 15 | 99.5 | 99.8 | 96.1 | 99.7 |
| 20 | 98.7 | 99.3 | 92.7 | 98.8 |
| 25 | 96.9 | 98.1 | 88.9 | 98.5 |
| 30 | 94.5 | 96.8 | 86.2 | 97.5 |

*Table S5. Mean Local Recall@1 (%) of the fixed maps on Oxford RobotCar, over the four VPR methods, in segments with
and without a turn.*

A segment has a turn if its heading changes by more than 45°, which holds for 15 of the 78 Oxford RobotCar segments.
The gain comes from these segments. At k = 20, their mean Local Recall@1 is 98.7% with view-change sampling, against
92.7% with uniform distance. In the other segments, the two samplings differ by at most 0.7 points, and uniform
distance is slightly higher at k = 25 and 30.

### With our constant selector

| Dataset | VPR method | View change (ours): Success | Map size (%) | Uniform distance: Success | Map size (%) |
|:--|:--|:-:|--:|:-:|--:|
| Nordland | MixVPR | **25/25** | 87.0 | **25/25** | 88.7 |
|  | CosPlace | **25/25** | 100.0 | **25/25** | 100.0 |
|  | MegaLoc | **25/25** | 56.3 | **25/25** | 59.3 |
|  | SALAD | **25/25** | 62.3 | **25/25** | 63.4 |
|  | **All** | **100/100** | 76.4 | **100/100** | 77.9 |
| Oxford RobotCar | MixVPR | **25/25** | 21.1 | **25/25** | 79.3 |
|  | CosPlace | **24/25** | 20.0 | 16/25 | 10.0 |
|  | MegaLoc | 24/25 | 13.6 | **25/25** | 21.1 |
|  | SALAD | 24/25 | 6.6 | **25/25** | 16.7 |
|  | **All** | **97/100** | 15.3 | 91/100 | 31.8 |
| **Both datasets** |  | **197/200** | 45.9 | 191/200 | 54.8 |

*Table S6. Success rate and map size of our constant selector with each sampling.*

- **Success and Map size:** as in Table S2. **Bold:** the highest success rate.

The selector picks its own k for each sampling, so a difference can show up in the success rate, the map size or both.

- **Oxford RobotCar:** with view-change sampling, the selector meets 97 of the 100 pairs with 15.3% of the references.
  With uniform distance, it meets 91 pairs with twice the references (31.8%). Per VPR method:
  - MixVPR meets all 25 pairs with both, but needs 79.3% of the references with uniform distance, against 21.1%.
  - CosPlace meets 16 pairs instead of 24 with uniform distance, with a smaller map (10.0% against 20.0%).
  - MegaLoc and SALAD each meet one more pair with uniform distance, but with larger maps (21.1% against 13.6%, and
    16.7% against 6.6%).
- **Nordland:** both meet all 100 pairs, at similar map sizes (76.4% and 77.9%). The selected maps are dense, where
  the two samplings differ little (Table S4).

## S4. Sampling maps

Where our selectors place the references, with MegaLoc, at three target pairs: (0.8, 0.8), (0.9, 0.9) and
(0.95, 0.95) for target Local Recall@1 and target RAR. Both selectors use the lookup estimates.

![Oxford RobotCar, MegaLoc: references kept by our selectors](images/ORC_megaloc.png)

*Figure S2. Oxford RobotCar, MegaLoc: references kept by our constant selector (left) and by our variable selector at
the constant selector's map size (right).*

![Nordland, MegaLoc: references kept by our selectors](images/nordland_megaloc.png)

*Figure S3. Nordland, MegaLoc: as in Figure S2.*

- **Colour:** the factor k of the reference's segment, from light (k = 1, dense) to dark (sparse).
- **Maps:** on Oxford RobotCar, each dot is a kept reference on the route of the first reference traverse (Ref1, in
  grey). On Nordland's 729 km route the references merge, so the route itself is coloured.
- **Strip below the maps:** k along the route, red for the constant selector and green for the variable one. Where
  only red shows, both selectors chose the same k everywhere.
- **Panel titles:** k, the number of references (in % of the full map), and the RAR on the query traverse.

At the same map size, the variable selector moves references between segments: denser where a segment needs it, sparser
elsewhere. On Oxford RobotCar at (0.95, 0.95), the constant selector uses k = 5 in every segment, while the variable
selector uses k = 2 to 15; both meet the target with 776 references (20.0%). On Nordland at (0.95, 0.95), both need the full map.
