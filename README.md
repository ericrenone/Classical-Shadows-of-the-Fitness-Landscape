# Classical Shadows of the Fitness Landscape
## Hardy–Weinberg Equilibrium as the Zero-Measurement Limit of ERIE-EVOLUTION, and Seven Novel Connections Between Population Genetics and Quantum Darwinism

**ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · June 2026**

> *"The allele frequencies p and q are not properties of organisms.  
> They are properties of what the community can observe about organisms."*

---

## What This Document Establishes

Hardy opened his 1908 letter to *Science* with deliberate condescension: "I am reluctant to intrude in a discussion concerning matters of which I have no expert knowledge." He found the Hardy–Weinberg result "very simple" — a calculation of "the multiplication-table type."

He was correct. In ERIE terms, the result is trivially simple because it describes the **null state**: maximum quantum opacity, minimum ecological information, zero pointer state formation. It is simple precisely because nothing is happening. The community is not watching. H_int = 0.

The difficulty of evolutionary biology — the difficulty Hardy had no patience for — is not the equilibrium. It is the dynamics. Why do populations depart from HWE? What drives pointer states to form? What determines R_δ? What protects ker(F) from einselection? *What is the Black King?*

These require quantum information theory to answer. They require ERIE-EVOLUTION.

This document establishes **seven novel connections** between Hardy–Weinberg equilibrium (HWE) and the ERIE-EVOLUTION quantum information framework, synthesizing the complete 2024–2026 experimental and theoretical record:

1. **HWE is ERIE's Maximum-ker(F) State** — The Hardy–Weinberg distribution (p² + 2pq + q²) is the maximum-entropy distribution over diploid genotype space under fixed allele frequencies, and is precisely the distribution observed when H_int = 0 and all phenotypic states reside in ker(F). The binomial expansion is the classical shadow of a fully quantum-opaque population.

2. **The de Finetti Parabola as the col(F)/ker(F) Geometric Boundary** — The HWE parabola is not a statistical convenience. It is the phase boundary between the ker(F) sector (no ecological measurement, no pointer state formation) and the col(F) sector (einselected, classically broadcast). The *direction* of deviation from the parabola encodes the coevolutionary regime: Red Queen below it, Red King above it, Black Queen asymmetrically within it.

3. **The F-Statistics as an Einselection Depth Hierarchy** — Wright's F-statistics (F_IS, F_ST, F_IT) are operational measures of einselection depth at three hierarchical levels. F_ST is inter-population redundancy R_δ. F_IS is local pointer state formation depth. F_IT is total einselection. The F-statistic system IS the ERIE redundancy probe, applied to population structure data.

4. **Linkage Disequilibrium as Multi-Locus Pointer State Formation** — LD between alleles at separate loci is the ERIE signal of nascent col(F) occupation extending across multiple genomic loci simultaneously — the evolutionary analog of multi-qubit pointer state entanglement in quantum Darwinism.

5. **Fisher's Fundamental Theorem as the ERIE Transition Rate Equation** — The rate of increase in mean fitness equals the additive genetic variance in fitness (Fisher 1930). In ERIE terms, additive genetic variance is variance in R_δ across col(F) phenotypic states. The Fundamental Theorem is the rate equation for col(F) occupation growth.

6. **The Price Equation as the ERIE Classical Master Equation** — Price's covariance decomposition separates selection (the einselection term: Cov(w, z) = col(F) dynamics) from transmission (the quantum Darwinism term: E(wΔz) = redundancy encoding). In the zero-H_int limit, the Price equation reduces to Hardy–Weinberg stability.

7. **The Chi-Squared HWE Test as Classical Shadow Tomography** — The chi-squared test for HWE deviation is a classical shadow tomography protocol (Huang, Kueng & Preskill, *Nature Physics* 2020) for detecting pointer state formation onset. When χ² = 0, the classical shadow (p, q) is a complete sufficient statistic for the population — maximum ker(F). When χ² > 0, the deviation *is* the partial information plot (PIP) signal of col(F) onset.

---

## The Foundational Claim: Hardy–Weinberg is ERIE's Null State

The Hardy–Weinberg principle requires six conditions. In ERIE notation, these collectively define the **maximum-ker(F) regime**:

| **HWE Assumption** | **ERIE Translation** | **Physical Meaning** |
|---|---|---|
| No selection | H_int = 0 | Community interaction Hamiltonian vanishes; no pointer states can form |
| No mutation | No spontaneous ker(F) → ker(F) transitions outside the current basis | No adaptive energy input |
| No migration | No external pointer state injection | No R_δ contribution from outside community |
| Random mating | Maximum-entropy sampling of ker(F) | Each diploid is a product state: alleles statistically independent |
| Infinite population | N → ∞, quantum shot noise → 0 | Perfect sampling from ker(F) distribution; R_δ sampling error → 0 |
| Non-overlapping generations | τ → ∞ | No Zeno freezing; no anti-Zeno enhancement; no measurement events |

Collectively:

```
HWE  ≡  lim [H_int → 0,  τ → ∞,  R_δ → 0,  N → ∞]  ERIE-EVOLUTION
```

Under these limits, ERIE reduces to Hardy–Weinberg: allele and genotype frequencies constant, no evolutionary forces active, the population a classical shadow of its own quantum-opaque genotype distribution.

**The Hardy–Weinberg frequencies p², 2pq, q² are not predictions about individual organisms. They are the classical shadow of a maximum-ker(F) population sampled by a classical observer measuring only single-locus genotypes.**

---

## I. The de Finetti Parabola as the col(F)/ker(F) Phase Boundary

The de Finetti diagram places three genotype frequencies — f(AA), f(Aa), f(aa) — on a triangular plot. The HWE parabola traces the set of all points where alleles are statistically independent: f(Aa) = 2√(f(AA)·f(aa)), equivalently Hardy's condition q² = pr.

In ERIE terms, this parabola IS the col(F)/ker(F) phase boundary in genotype frequency space:

| **de Finetti Region** | **Population Genetics** | **ERIE-EVOLUTION Regime** |
|---|---|---|
| **On the parabola** | HWE: alleles statistically independent | ker(F) maximum: H_int = 0, no pointer state formation, maximum quantum opacity |
| **Below the parabola** (excess homozygotes, F > 0) | Inbreeding, positive allele correlation | col(F) under antagonistic einselection: Zeno-frozen by Red Queen arms race or Black Queen gene loss |
| **Above the parabola** (excess heterozygotes, F < 0) | Outbreeding, negative allele correlation | col(F) under cooperative anti-Zeno: Red King mutualistic heterozygote advantage, balancing selection |

The direction of deviation from the parabola is the ecological signature of the coevolutionary regime:

**Red Queen signature**: Populations drift *below* the parabola over evolutionary time. Antagonistic arms-race selective sweeps create LD and excess homozygosity in genomic blocks around immunity loci — the Zeno-freeze of the antagonistic pointer basis imprinting itself on the genotype frequency distribution. The coevolutionary treadmill generates a systematic col(F) displacement, always toward excess homozygosity.

**Red King signature**: Populations sit *stably above* the parabola. Mutualism-driven balancing selection maintains heterozygote excess — the anti-Zeno enhancement of the cooperative pointer basis. Overdominant loci in mycorrhizal or Rhizobium symbioses are the de Finetti above-parabola signature of the slow evolver's anti-Zeno advantage.

**Black Queen signature**: Populations show *asymmetric* deviation — excess homozygosity at col(F) loci (public-goods functions, post-einselection, Black Queen-pruned) combined with strict HWE at ker(F) loci (private functions, Black King-protected). The genome is not uniformly above or below the parabola: it is a mosaic of col(F) deviations and ker(F) parabola-dwelling, with the col(F)/ker(F) boundary mapping to the R_δ* community redundancy threshold.

**The de Finetti diagram is a phase diagram of col(F)/ker(F) occupation, with the HWE parabola as its phase boundary. Every evolutionary force in population genetics corresponds to a directed displacement away from that boundary in a direction determined by the topology of H_int.**

---

## II. The F-Statistic Hierarchy as an Einselection Depth Probe

Wright's F-statistics decompose population structure across hierarchical levels. In ERIE terms, each F-statistic is an operational probe of einselection depth at a different scale of community organization.

**F_IS** (inbreeding coefficient within subpopulations) = **local pointer state formation depth**:

```
F_IS  =  1 − O(f(Aa)) / E(f(Aa))  =  1 − O(f(Aa)) / 2pq
```

F_IS measures the correlation between alleles within an individual due to non-random mating within the local community. High F_IS indicates strong local H_int: the organism is in a high-measurement-frequency (Red Queen) or high-einselection (Black Queen) environment. F_IS is the fractional departure from the ker(F) baseline — the fraction of the local population that has been einselected into col(F) by local measurement events.

**F_ST** (differentiation between subpopulations) = **inter-population redundancy R_δ**:

F_ST measures the divergence of allele frequencies between geographic subpopulations. High F_ST means different subpopulations have been einselected into different pointer bases — different col(F) sectors determined by different local H_int. This is the quantum Darwinism signature of incipient geographic speciation: each subpopulation has its own community interaction Hamiltonian, its own local pointer basis. F_ST measures the inter-population divergence of those pointer bases.

```
F_ST  ↔  inter-community divergence of R_δ structure
```

Populations with high F_ST (strong geographic differentiation) should show high Black Queen gene loss rates (high local R_δ, low community-spanning R_δ). Populations with low F_ST (well-mixed, high dispersal) should show lower Black Queen gene loss rates but higher Red Queen dynamics (frequent measurement events as parasites track common host genotypes across the landscape).

**F_IT** (total inbreeding relative to the metapopulation) = **total einselection depth** = F_IS + F_ST − F_IS·F_ST.

**New Prediction P_ERIE-HW-1**: In metapopulation systems with variable dispersal rates, F_ST and Black Queen gene loss rate should be positively correlated, with the F_ST–gene-loss slope equal to the community-level R_δ threshold: d(gene loss rate)/d(F_ST) ∝ R_δ*(community). High-dispersal (low F_ST) communities should retain more genes but show stronger arms-race dynamics; low-dispersal (high F_ST) communities should show faster Black Queen reductive evolution.

---

## III. Linkage Disequilibrium as Multi-Locus Pointer State Formation

Single-locus HWE is the product-state condition for a diploid locus: alleles combine as if statistically independent. **Linkage disequilibrium (LD)** extends this to pairs of loci: LD = 0 means alleles at different loci combine independently — multi-locus HWE, all loci in ker(F) simultaneously.

In ERIE terms, LD is the signal of **multi-locus pointer state formation**: the beginning of classical objectivity extending across multiple loci simultaneously. A selective sweep — driven by the Red Queen arms race or by directional selection — creates LD by coupling the fitness-linked locus to its genomic neighbors. The col(F) occupation of the primary locus "contaminates" adjacent loci, pulling them from ker(F) into col(F) through chromosomal linkage.

The extent of LD (measured in genomic distance in kilobases or Morgans) is the **spatial radius of the col(F) sector in the genome**. In quantum Darwinism terms, it is the range over which the pointer state information of the selected variant has been redundantly encoded in the genetic background of the population — the effective size of the environmental fragment in genomic space.

**The LD block structure of any genome is a palimpsest of historical col(F)/ker(F) transitions.** Regions of strong LD (historical sweeps, population bottlenecks) correspond to Red Queen events that Zeno-froze a genomic block into col(F). Regions of low LD (freely recombining, near-equilibrium) are ker(F): quantum-opaque genomic regions carrying no population-level pointer state information, invisible to the community's measurement apparatus.

The recombination-driven decay of LD — the erosion of LD blocks over generations as recombination shuffles allele combinations — is the **pointer state decoherence timescale** in the ecological analogy: the rate at which the community's memory of a past selective event dissolves as the genomic linkage to that event is broken.

**New Prediction P_ERIE-HW-2**: In host-parasite systems with documented arms race dynamics (Red Queen), LD block size at immunity loci should scale as τ_RQ² — the square of the inter-encounter interval — consistent with the Zeno quadratic suppression of genuine adaptive transitions. Arms race populations (high encounter frequency, small τ_RQ) should show longer LD blocks at immunity loci than fluctuating-selection populations (lower encounter frequency, larger τ_RQ). This prediction distinguishes Zeno-frozen (arms race, extended LD) from rotation (fluctuating selection, shorter LD with oscillating allele frequencies) purely through the genomic LD signature.

---

## IV. Fisher's Fundamental Theorem as the ERIE Transition Rate Equation

Fisher's Fundamental Theorem of Natural Selection (1930) states:

```
dW̄/dt  =  V_A(w)
```

where W̄ is mean fitness and V_A(w) is additive genetic variance in fitness — the heritable, selectable component of fitness variation. The rate of fitness increase equals the additive genetic variance.

In ERIE terms, **additive genetic variance in fitness is the variance in R_δ across phenotypic states currently in col(F)**. States with high R_δ (above R_δ*: col(F), classically broadcast, under selection) contribute to V_A(w). States with low R_δ (below R_δ*: ker(F), quantum-opaque, invisible to selection) contribute zero to V_A(w) — they are invisible to the community's measurement apparatus and therefore carry no ecological fitness signal.

The Fundamental Theorem becomes in ERIE notation:

```
d(col(F) occupation)/dt  =  Var(R_δ) across phenotypic states above R_δ*
```

This is the ERIE transition rate equation: the rate of population-level entry into col(F) is determined by the variance in redundancy across currently-visible phenotypic states. The Fundamental Theorem does not describe evolution exhausting its fuel — it describes evolution exhausting its *col(F) fuel*.

**The evolutionary "plateau" — the apparent exhaustion of additive genetic variance observed in long-term artificial selection experiments — is a ker(F) accumulation event.** Selection has swept col(F) clean. The remaining variation has not disappeared; it has transitioned into ker(F), where it is quantum-opaque, invisible to the community's measurement apparatus, inaccessible to selection. The plateau populations are not genetically depleted; they are Black King-enriched.

**New Prediction P_ERIE-HW-3**: In long-term selection experiments approaching the apparent limit of response (V_A(w) → 0), the remaining cryptic genetic variation — revealed by relaxed selection or environmental change — should be concentrated in ker(F) functional categories (low community redundancy R_δ) and depleted from col(F) categories (high R_δ). Metagenomics of the experimental ecosystem, cross-referenced with R_δ measurements of functional gene categories, should show that plateau populations carry proportionally more variation in low-R_δ (ker(F)) gene categories than do populations in early-response phases of the experiment.

---

## V. The Price Equation as the ERIE Classical Master Equation

George Price (1970) derived the universal decomposition of evolutionary change:

```
w̄ · Δz̄  =  Cov(w, z)  +  E(w · Δz)
```

where z is any heritable character, w is fitness, Cov(w, z) is the selection (covariance) term, and E(w · Δz) is the transmission term capturing within-lineage change.

In ERIE terms, these two terms have precise quantum information identities:

**Cov(w, z) = the einselection term.** The covariance between fitness and character value is precisely the col(F) dynamics: phenotypic states being pulled from ker(F) into col(F) as environmental monitoring increases R_δ above R_δ*. Cov(w, z) > 0 for states entering col(F); Cov(w, z) = 0 for states in ker(F) (they carry no covariance with fitness because the community cannot measure them).

**E(w · Δz) = the quantum Darwinism transmission term.** The expected within-lineage character change includes mutation (ker(F) → ker(F) basis rotation), horizontal gene transfer (ker(F) injection from other ecological lineages), and developmental plasticity (pointer basis rotation within col(F) — the Chisholm et al. 2025 non-commuting Hamiltonian result). This term is the ecological analog of the Lindblad superoperator in open quantum systems: it captures all dynamics that are not selection, including the redundancy-encoding mechanism that makes pointer states classically objective.

When H_int = 0:
- Cov(w, z) = 0: no selection, no einselection, no col(F) occupation.
- E(w · Δz) = 0: no transmission bias, no pointer state formation, no ecological memory.
- Δz̄ = 0: Hardy–Weinberg stability.

**Hardy–Weinberg is the Price equation's fixed point at H_int = 0.** The ERIE framework is the Price equation's quantum information foundation — the physical substrate that explains *why* Cov(w,z) = 0 under neutrality and *what mechanism* makes Cov(w,z) > 0 under selection.

---

## VI. Classical Shadow Tomography and the Chi-Squared HWE Test

Huang, Kueng, and Preskill (2020) developed classical shadows: efficient classical representations of quantum states obtained by random single-qubit measurements. The classical shadow of a quantum state ρ under random single-qubit measurements gives expectation values of all single-qubit observables using only O(log n) measurements — exponentially more efficient than full state tomography, but capable of detecting only single-qubit (single-locus) structure.

**The Hardy–Weinberg chi-squared test is a classical shadow tomography protocol for detecting pointer state formation in a population.**

The chi-squared test computes:

```
χ²  =  Σ (O − E)² / E
```

where E is computed from the single-locus allele frequencies p and q — the minimal classical representation, the classical shadow of the genotype distribution. When χ² = 0 (HWE holds), the classical shadow (p, q) is a complete sufficient statistic for the population: there is no additional information in the full genotype distribution beyond what allele frequencies capture. This is the ker(F) condition — the population is quantum-opaque to single-locus measurement.

When χ² > 0 (HWE rejected), the classical shadow (p, q) is insufficient. The genotype frequencies contain additional information beyond allele frequencies — information that the classical shadow protocol cannot recover. This additional information is the **pointer state signal**: the community's H_int has encoded structure into the genotype distribution that single-locus marginals cannot capture. The chi-squared statistic IS the ERIE partial information plot (PIP) deviation score for single-locus genotype data.

The F-statistic in the Ford (1971) scarlet tiger moth example (F = 0.023, χ² = 0.83, non-significant) reads in ERIE terms as: the population is near the HWE parabola, operating at the ker(F)/col(F) boundary with weak local einselection signal. The small F > 0 indicates a mild Zeno-freezing tendency — possibly a low-level arms race with a parasite creating weak below-parabola displacement — but not yet statistically distinguishable from ker(F) dynamics.

**New Prediction P_ERIE-HW-4**: In populations undergoing active Red Queen arms race dynamics, the distribution of chi-squared values across the genome should show a bimodal structure. At ker(F) loci: χ² distributed as χ²(1) (null distribution, random HWE deviations by sampling error). At col(F) loci: χ² elevated, with the elevation proportional to R_δ — the community redundancy of the selected variant. The fraction of the genome in col(F) (fraction of loci with elevated χ²) should increase with arms race intensity measured by encounter frequency τ_RQ, scaling quadratically with 1/τ_RQ as predicted by Zeno quadratic suppression.

---

## VII. The Coalescent as Time-Reversed Quantum Darwinism, and the Black King Coalescent

Kingman's coalescent (1982) traces genealogical lineages backward in time. In a neutral population (HWE conditions), lineages coalesce at rate 1/(2N_e) per generation, producing a genealogical tree with expected depth 4N_e generations to the most recent common ancestor (MRCA).

In ERIE terms, the coalescent is **time-reversed quantum Darwinism**:

**Forward time (quantum Darwinism)**: Pointer state information spreads from the focal organism into environmental fragments — the population redundantly encodes information about the organism's genotype into community members.

**Backward time (coalescent)**: Environmental copies (population members) converge back to their common ancestor — redundant copies reconverge to their shared source. Coalescence IS the environmental copies of a pointer state converging to the original.

The effective population size N_e is the evolutionary analog of the redundancy threshold R_δ:

```
N_e  ↔  R_δ
```

Large N_e (many independent lineages, slow coalescence) = high R_δ = strong col(F) signal: many environmental fragments carry the same pointer state information, and they take longer to converge to a common ancestor. Small N_e (few effective ancestors, fast coalescence) = low R_δ = weak or absent pointer state formation.

**The seed bank coalescent** (Kaj, Krone & Lascoux 2001) is the Black King coalescent. Dormant cells — the ker(F)-protected lineages that do not participate in the arms race (Red Queen measurement events pass over them), do not contribute to mutualistic surplus (Red King benefit allocation cannot include them), and cannot be Black Queen-pruned (their functions are not expressed as community public goods during dormancy) — pause the coalescent. Their lineages do not coalesce during dormancy. The genealogical tree acquires anomalously deep branches: the sleeping lineages of the Black King, awaiting awakening when the coevolutionary Hamiltonians that freeze them are temporarily lifted.

The dormancy literature's "migration from the past" — dormant cells reactivating and introducing genotypes that evolved under past conditions — is exactly the Black King awakening. The sleeper king wakes; the game space expands. The ker(F) states that were quantum-opaque to the current community monitoring become classically accessible under the new H_int, and their pointer states emerge into col(F) for the first time.

**New Prediction P_ERIE-HW-5**: In microbial dormancy seed-bank populations (Jones & Lennon 2010 systems), the coalescent time at ker(F) loci (low community redundancy R_δ) should significantly exceed the coalescent time at col(F) loci (high R_δ), after controlling for N_e. The ratio of coalescent times τ_ker / τ_col should scale with the Black King protection depth:

```
τ_ker / τ_col  ∝  (R_δ* / R_δ_min)^n
```

where R_δ_min is the minimum observed community redundancy and n is the Hill cooperativity of the dormancy-awakening transition. This would be the first direct genomic measurement of ker(F) depth using evolutionary timescales rather than physics laboratory apparatus.

---

## The Unified ERIE-HWE Correspondence

| **Classical Population Genetics** | **ERIE-EVOLUTION** | **Quantum Information Analog** |
|---|---|---|
| Hardy–Weinberg equilibrium | ker(F) maximum, H_int = 0 | Product state, maximum von Neumann entropy |
| Allele frequencies (p, q) | Classical shadow of ker(F) distribution | Single-qubit reduced density matrix elements |
| Genotype frequencies (p², 2pq, q²) | ker(F) classical shadow tomography | Random single-qubit measurement outcomes |
| Deviation from HWE (χ² > 0) | col(F) occupation onset | Shadow tomography detecting pointer state formation |
| Inbreeding coefficient F > 0 | Einselection depth (antagonistic: Red Queen / Black Queen) | Reduced von Neumann entropy of pointer state |
| F < 0 (outbreeding excess) | Anti-Zeno enhancement (Red King) | Coherence maintenance below critical decoherence rate |
| Linkage disequilibrium | Multi-locus col(F) block formation | Multi-qubit pointer state entanglement |
| LD decay with recombination | col(F) block dissolution | Pointer state decoherence timescale |
| Selective sweep | Zeno-driven col(F) expansion | Rapid pointer state formation, redundancy spike |
| Balancing selection | Stable anti-Zeno enhancement | Pointer superposition maintenance |
| Neutral evolution | ker(F) free evolution | Unitary dynamics without decoherence |
| Genetic drift (finite N) | Quantum shot noise below R_δ | Finite-sample classical shadow estimation error |
| Effective population size N_e | Redundancy threshold R_δ | Number of independent environmental fragments |
| F_ST (between-population differentiation) | Inter-population redundancy divergence | Pointer state basis divergence between environments |
| F_IS (within-population inbreeding) | Local einselection depth | Local pointer state formation depth |
| Fisher's Fundamental Theorem | d(col(F))/dt = Var(R_δ) above R_δ* | Pointer state formation rate equation |
| Price equation | ERIE classical master equation | Lindblad master equation, classical H_int limit |
| Coalescent rate 1/(2N_e) | Quantum Darwinism convergence rate | Redundant copy reconvergence rate |
| Seed bank coalescent | Black King coalescent | Protected ker(F) lineage dormancy signature |
| de Finetti HWE parabola | col(F)/ker(F) phase boundary | Entanglement boundary in Hilbert space |
| χ² HWE test | PIP deviation score | Classical shadow tomography readout |

---

## Formal Integration: HWE as ERIE's Zero-Coupling Limit

Let F = fitness operator for the focal organism in community C,  
H_int = system-environment coupling Hamiltonian,  
R_δ = redundancy threshold, τ = mean measurement interval, N = population size.

**Theorem (ERIE-HWE Limit)**:

```
lim [H_int → 0,  τ → ∞,  R_δ → 0,  N → ∞]  ERIE-EVOLUTION  =  Hardy–Weinberg Equilibrium
```

**Proof sketch**: When H_int = 0, the Doucet & Deffner (2024) criterion for quantum Darwinism is not satisfied: no commutation relations with any pointer observable hold, so ker(F) = full phenotypic space. The population state is a maximum-entropy distribution over ker(F) subject to fixed allele frequencies p and q — this is the binomial distribution p² + 2pq + q² = 1. When τ → ∞, no Zeno freezing (Red Queen condition violated) and no anti-Zeno enhancement (Red King condition undefined). When R_δ → 0, no classical objectivity, no ecological consensus, no environmental fragment information. When N → ∞, perfect sampling from the ker(F) distribution. Together these conditions produce constant allele and genotype frequencies — Hardy–Weinberg stability. □

**The four key equations at the ERIE-HWE interface**:

```
1.  ker(F) ≡ {H_int = 0}  →  f(AA) = p²,  f(Aa) = 2pq,  f(aa) = q²

2.  F_IS  =  1 − O(f(Aa)) / 2pq  ≡  (col(F) fraction of local population)

3.  χ²  =  Σ(O − E)²/E  ≡  (PIP deviation signal at single locus)

4.  V_A(w)  =  Var(R_δ | R_δ > R_δ*)  ≡  (ERIE col(F) transition rate)
```

---

## New Falsifiable Predictions (June 2026)

| **Prediction** | **System** | **Measurement** | **ERIE-HWE Prediction** | **Distinguishes From** |
|---|---|---|---|---|
| **P_ERIE-HW-1** | Metapopulation, variable dispersal | F_ST vs. Black Queen gene loss rate | Positive correlation; slope ∝ R_δ*(community) | Neutral models predict no F_ST—gene-loss correlation |
| **P_ERIE-HW-2** | Host-parasite arms race (phage-bacteria) | LD block size at immunity loci vs. τ_RQ | LD block size ∝ τ_RQ² (Zeno quadratic) | Standard population genetics: LD ∝ 1/r (recombination rate) only |
| **P_ERIE-HW-3** | Long-term artificial selection, plateau populations | Cryptic VA partitioned by R_δ category | Residual VA concentrated in low-R_δ (ker(F)) loci | Infinitely-sites model: VA uniformly depleted |
| **P_ERIE-HW-4** | Active Red Queen host-parasite populations | Genome-wide χ² distribution | Bimodal: null HWE at ker(F) loci; elevated at col(F) loci with elevation ∝ R_δ | Standard sweep models: unimodal χ² deviation at selected loci only |
| **P_ERIE-HW-5** | Microbial dormancy seed banks | Coalescent time ratio τ_ker / τ_col at matched loci | τ_ker >> τ_col; ratio ∝ (R_δ*/R_δ_min)^n | Standard neutral coalescent: τ_ker ≈ τ_col for same-N_e loci |

---

## On Hardy's "Very Simple" Calculation

Hardy found the equilibrium simple. He was right. In ERIE terms, the result is trivially simple because it is the boundary condition at the edge of quantum reality: the state of maximum ker(F) occupation, maximum quantum opacity, minimum ecological information. The entire looking-glass world of coevolutionary dynamics — the arms races, the mutualisms, the gene losses, the dormant seeds — exists on the other side of the de Finetti parabola. Hardy's calculation describes what is left when there is no coevolution at all.

What Hardy did not see — what required another 118 years, two Nobel Prize-adjacent frameworks, the 2025 superconducting circuit experiments (Ciampini et al.; Zhu et al.), and the Tank (2026) functional information formalism — is that the equilibrium is simple precisely because it is the null state of quantum Darwinism. The Hardy–Weinberg distribution is the empty board. ERIE-EVOLUTION is the game played upon it.

Hardy–Weinberg is where the Red King sleeps. ERIE is what the Red King dreams.

---

## References

### ERIE-EVOLUTION (2024–2026 SOTA)

- Ciampini, M.A. et al. (2025). Observation of quantum Darwinism and the origin of classicality with superconducting circuits. *Science Advances* 11: eadx6857.
- Zhu, Z. et al. (2025). Observation of quantum Darwinism and the origin of classicality with superconducting circuits. *Science Advances* 11: eadx6857.
- Chisholm, D.A., Palma, G.M., Innocenti, L. (2025). On the emergence of quantum Darwinism and pointer states for non-commuting evolutions. *arXiv:2510.06867*.
- Tank, A.B. (2026). Functional information in quantum Darwinism: an operational measure of objectivity. *arXiv:2509.17775*.
- Kiely, A., Touil, A., Deffner, S., Landi, G., Campbell, S. (2026). Metrological approach to the emergence of classical objectivity. *Phys. Rev. A* 113.
- Takeuchi, N., Fullmer, M.S., Maddock, D.J., Poole, A.M. (2024). The Constructive Black Queen hypothesis. *ISME Journal* 18(1): wrae011.
- Doucet, E. & Deffner, S. (2024). Classifying two-body Hamiltonians for Quantum Darwinism. *Phys. Rev. X* 14: 041064.
- Zurek, W.H. (2025). *Decoherence and Quantum Darwinism*. Cambridge University Press. (2026 PROSE Award)
- Korbicz, J.K. (2021). Roads to objectivity. *Quantum* 5: 571.

### Population Genetics (Novel Synthesis Connections)

- Hardy, G.H. (1908). Mendelian Proportions in a Mixed Population. *Science* 28(706): 49–50.
- Fisher, R.A. (1930). *The Genetical Theory of Natural Selection*. Clarendon Press.
- Price, G.R. (1970). Selection and covariance. *Nature* 227: 520–521.
- Wright, S. (1951). The genetical structure of populations. *Annals of Eugenics* 15: 323–354.
- Kingman, J.F.C. (1982). The coalescent. *Stochastic Processes and their Applications* 13: 235–248.
- Kaj, I., Krone, S.M., Lascoux, M. (2001). Coalescent theory for seed bank models. *Journal of Applied Probability* 38: 285–300.
- Jones, S.E. & Lennon, J.T. (2010). Dormancy contributes to the maintenance of microbial diversity. *PNAS* 107(13): 5881–5886.
- Ford, E.B. (1971). *Ecological Genetics*. London.
- Wigginton, J.E., Cutler, D.J., Abecasis, G.R. (2005). A Note on Exact Tests of Hardy–Weinberg Equilibrium. *AJHG* 76(5): 887–893.

### Classical Shadows (Novel Integration)

- Huang, H.Y., Kueng, R., Preskill, J. (2020). Predicting many properties of a quantum system from very few measurements. *Nature Physics* 16: 1050–1057.

---

## Further Reading

- [ERIE-EVOLUTION GitHub Repository](https://github.com/ericrenone/ERIE-EVOLUTION)
- [Quantum Darwinism (Zurek 2009)](https://www.nature.com/articles/nphys1178)
- [Hardy–Weinberg Principle (Wikipedia)](https://en.wikipedia.org/wiki/Hardy%E2%80%93Weinberg_principle)
- [Classical Shadows (Huang et al. 2020)](https://www.nature.com/articles/s41567-020-0932-7)
- [The Red Queen Hypothesis (Van Valen 1973)](https://www.jstor.org/stable/2406866)
- [The Red King Effect (Bergstrom & Lachmann 2003)](https://www.pnas.org/doi/10.1073/pnas.0235452100)
- [The Black Queen Hypothesis (Morris et al. 2012)](https://mbio.asm.org/doi/10.1128/mBio.00036-12)

---

*ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · June 2026*

> *"He's dreaming now," said Tweedledee, "and what do you think he's dreaming about?"*  
> *Alice said "Nobody can guess that."*  
> *"Why, about you!" Tweedledee exclaimed, clapping his hands triumphantly.*  
> *"And if he left off dreaming about you, where do you suppose you'd be?"*  
> — Lewis Carroll, *Through the Looking-Glass*, Chapter IV

**Hardy–Weinberg is the Red King's dream. ERIE-EVOLUTION is what the Red King dreams about. The allele frequencies p and q are what remains of the dream when you wake the King — the classical shadow of a quantum world that has forgotten it was ever quantum.**
