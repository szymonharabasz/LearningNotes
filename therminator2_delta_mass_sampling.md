# Δ(1232) mass sampling in THERMINATOR 2 — why masses fall below threshold, and how to do it better

*Status (2026-12-07): analysed, **not implemented**. The current code avoids the crash with a workaround
(commit `f6f97dc` on branch `coulomb-afterburner-fixes`). This note explains the background, the problem in the
current implementation and a plan for a better one, with all the data needed, so that it can be implemented
later without the original conversation.*

Repository: `/Users/harabasz/therminator2_github_new3/therminator2` (GSI copy: `/u/harabasz/therminator2_github_new3/therminator2`).

---

## 1. Physics background (basic level)

### 1.1 The Δ is not a particle with one mass
The Δ(1232) is a resonance: a short-lived state that decays to a nucleon and a pion (Δ → N π) with a width
Γ ≈ 117 MeV. Each Δ produced in a collision has its own mass M, distributed around 1.232 GeV. A thermal model
must therefore draw M from a *mass distribution* (spectral function) for each Δ.

### 1.2 Where the distribution comes from: the phase shift
In π N scattering the Δ shows up in one partial wave, called **P33**: orbital angular momentum ℓ = 1 (P),
isospin 3/2 and total spin 3/2 (the "33"). The scattering in each partial wave is described by a *phase shift*
δ(M), an angle that depends on the π N invariant mass M:
- far below the resonance δ ≈ 0;
- at the resonance mass δ passes through 90° (π/2);
- far above it δ approaches 180° (π).

The mass distribution of the resonance is the **derivative of the phase shift**:

    B(M) ∝ dδ/dM          (Beth–Uhlenbeck; sometimes written B(M) = (2/π) dδ/dM)

Where δ rises quickly (around 1.23 GeV) the probability is large; where δ is flat, it is small. The constant in
front does not matter for sampling.

A very useful consequence: the probability to find a mass *below* x is the integral of B, i.e. simply

    P(M < x) = [δ(x) − δ(M_min)] / [δ(M_max) − δ(M_min)]

so the phase shift itself is the cumulative distribution function (CDF). No derivative is needed to sample.

### 1.3 Thresholds
A Δ can only decay to N π if its mass is at least the sum of the daughter masses (the *threshold*). The
thresholds differ with the charge state because the masses of p, n, π±, π⁰ differ slightly (values from
`share/particles.data`, GeV):

| Decay | Threshold (GeV) | Which Δ |
|---|---|---|
| p π⁰ | 1.07325 | Δ⁺ |
| n π⁰ | 1.07454 | Δ⁰ |
| p π± | 1.07784 | Δ⁺⁺ (p π⁺), Δ⁰ (p π⁻) |
| n π± | 1.07914 | Δ⁺ (n π⁺), **Δ⁻ (n π⁻, its only channel)** |

Masses used: m_p = 0.9382720, m_n = 0.9395653, m_π± = 0.1395699, m_π⁰ = 0.1349764.

### 1.4 Threshold behaviour of a P wave
Near threshold a P-wave phase shift grows like q³, where q is the pion momentum in the Δ rest frame, and
q ∝ √(M − M_th). Hence δ ∝ (M − M_th)^{3/2} and the density dδ/dM ∝ (M − M_th)^{1/2}: it is **zero at the
threshold** and rises steeply. The data below follow this exactly: δ ≈ 9.87 · (M − 1.078)^{3/2} for the first
four points (9.87, 9.77, 9.88, 10.12).

---

## 2. Current implementation

`build/src/Model.cxx`:
- `TH1F *p33()` (around line 147) holds two hard-coded tables:
  - `y5` — "original from PML", filled into **`hBform`**: `new TH1F("hBform","B(m)",134,1.078,1.743)`.
    **This one is used** (`return h5;`).
  - `y4` — "vova" eBW, filled into `hV`: `new TH1F("hV","V(m)",134,1.073,1.748)`. Not used.
- `Model::CalcMassDistr` (around line 255): for |PDG| = 2224, 2214, 2114, 1114 it draws `m = distr->GetRandom()`
  (ROOT picks a bin by its content, then a uniform position inside the bin) and returns
  `statWeight = distr->Interpolate(m)`. Other particles get their nominal mass.
- Called through `Model::GetParticleMass` from `Model_SR::GetIntegrand` (and `Model_BlastWave`). In `Model_SR`
  the returned weight `spectralFunctionWeight` is **not used**; the sampled mass enters the thermal integrand,
  so the final mass distribution is B(M) times the thermal factor (accept/reject on the integrand).

The workaround of commit `f6f97dc` (Oct 2026):
- `ParticleType::GetDecayThreshold()` — lowest sum of daughter masses over the decay channels (set by
  `Parser::ReadSHAREDecays`).
- `CalcMassDistr` redraws masses below that threshold + 1e-5 GeV (margin for single-precision momenta).
- `ParticleDecayer::DecayParticle` chooses only among channels open at the actual mass (new overloads
  `DecayTable::ChooseDecayChannel(OrNot)(prob, open)`); if none is open, the particle is not decayed.

Without this, a Δ⁻ below 1.07914 GeV got `sqrt(negative)` in `TwoBodyDecay` → NaN daughters (and in the Coulomb
afterburner a whole NaN event).

---

## 3. What is wrong with the current table

Comparison with the phase-shift file (section 6): `y5[i]` equals the **central-difference derivative**
(δ_{i+1} − δ_{i−1}) / (2 · 0.005 GeV) of the P33 phase shift **at the grid point** M_i = 1.078 + 0.005·i GeV,
i = 0 … 133 (last point 1.743 GeV); agreement within 0.3 % from i = 2 on. So the derivative was computed
correctly, but the values were put into the histogram wrongly:

1. **Off by one (fence post).** 134 points span 133 intervals (1.078 … 1.743), but the histogram spreads them over
   134 bins on the same range: bin width 4.963 MeV instead of 5 MeV.
2. **Half-bin shift.** A point value at M_i becomes the content of the bin *starting* at about M_i, so the density
   is shifted upwards by ≈ 2.5 MeV at the low end (the shift shrinks to −2.4 MeV at the top because of 1.).
3. **Wrong first bin.** Bin 1 gets y5[0] = 0.488, the value at threshold, which should be 0 for a P wave; with the
   uniform sampling inside the bin, masses come out down to exactly 1.078 GeV.
4. **One table for all charge states.** The data are from π±p scattering; the table starts at 1.078 GeV ≈ the
   p π± threshold (1.07784). The Δ⁻ threshold n π⁻ is 1.07914 GeV, higher. **Even a perfectly built histogram**
   would put a fraction δ(1.07914)/δ(1.743) ≈ 9.87·(0.00114)^{1.5}/3.111 ≈ 1.2·10⁻⁴ of the masses below it.

Numbers:

| | mean mass (GeV) | fraction below n π± threshold |
|---|---|---|
| current histogram `hBform` | 1.27278 | 1.8·10⁻⁴ |
| exact CDF from δ (linear interpolation of δ) | 1.27157 | 2.6·10⁻⁴ (linear interpolation overestimates near threshold) |
| exact CDF with the q³ law near threshold | ≈1.2716 | ≈1.2·10⁻⁴ |

So the binning is a small effect on the shape (≈1 MeV on the mean), and the sub-threshold masses come from
point 4: they cannot be fixed by better binning alone.

---

## 4. Proposed implementation

### 4.1 Sample from the phase shift (inverse CDF), no histogram
1. Keep the table of δ(M_i), M_i = 1.078 + 0.005·i, i = 0 … 134 (up to 1.748; δ is monotonic there — it is
   *not* monotonic over the whole file up to 2.878 GeV, so do not use the full range blindly). Decide the upper
   end: the current histogram stops at 1.743 GeV (δ = 3.111, 178.3°); keep 1.743 or 1.748 for compatibility.
2. Draw u uniformly in [0, δ(M_max)] (δ(M_min) = 0).
3. Find the interval with δ_i ≤ u < δ_{i+1} (binary search) and invert inside it:
   - for i ≥ 1: linear interpolation of δ (density constant within 5 MeV — fine);
   - for i = 0 (first 5 MeV): use the threshold law δ = c·(M − M_0)^{3/2} with c = δ_1/(0.005)^{3/2}, i.e.
     M = M_0 + (u/c)^{2/3}. This keeps the density zero at threshold.
4. Weight (if ever needed): dδ/dM at the sampled mass from the same interpolation (constant per interval, or
   (3/2)·c·(M−M_0)^{1/2} in the first one). Currently unused in `Model_SR`.

### 4.2 Measure the mass from each Δ's own threshold
Sample M′ as in 4.1 (table threshold M_0 = 1.078) and set

    M = M_th(Δ) + (M′ − M_0)

with M_th(Δ) = `aPartType->GetDecayThreshold()` (lowest decay threshold, already available). This treats the
isospin partners as having the same distribution in the energy above their own threshold (standard
approximation). Shifts: Δ⁻ +1.14 MeV (n π⁻), Δ⁺⁺ −0.16 MeV (p π⁺), Δ⁰ −3.46 MeV (n π⁰), Δ⁺ −4.75 MeV (p π⁰) —
negligible against Γ ≈ 117 MeV. (Using q instead of M − M_th would be more precise but is not worth it.)

Consequences:
- No mass below the lowest threshold by construction → the redraw loop and the 1e-5 margin in
  `CalcMassDistr` can be dropped (or kept as an assertion). M = M_th exactly has probability 0; if desired keep a
  tiny margin for the float momenta.
- **Keep the channel choice in `ParticleDecayer`** from `f6f97dc`: a Δ⁺ between 1.07325 (p π⁰) and 1.07914 (n π⁺)
  must not choose n π⁺.
- If `GetDecayThreshold()` is 0 (no channels read), fall back to M_th = M_0.

### 4.3 Where the data live
Options: (a) put `piN.dat` (or only M and the P33 column) into `share/` and read it once (path from the
`ShareDir` setting, like the other `share/` files); (b) hard-code the 135 values of section 6 in `Model.cxx`
replacing `y5`/`y4`. (b) is closest to the current code; (a) is cleaner. The file has CRLF line endings and a
header line starting with `#`.

### 4.4 Code changes (checklist)
- `Model.cxx`: replace `p33()` and the Δ branch of `CalcMassDistr` by the new sampler (a small class or static
  function with the table and the inverse CDF). Use ROOT's global generator (`gRandom`) as `GetRandom()` does now,
  so the seeding from the configuration (commit `b646477`) still applies — or `mRandom` if Model has one (check).
- Remove or comment the unused `y4`/`hV` table.
- Note: changing the sampling changes the random sequence, and the multiplicity cache
  `sr/fmultiplicity_<hash>.txt` was computed with the old masses — delete it for runs with the new sampling.

### 4.5 Tests
- Standalone ROOT macro: draw 10⁷ masses per charge state, check (1) none below its threshold, (2) the histogram
  of M′ follows dδ/dM (compare with finite differences of δ), (3) the mean ≈ 1.2716 GeV for M′, (4) near
  threshold the density ∝ √(M − M_th).
- Short generator run (few events, `CoulombTimeSteps = 0`): no "No decay channel … open" messages for Δ, no NaN.
- `checks/coulomb/run.sh` must still pass (it does not use Δ masses directly, but run it anyway).

---

## 5. The data file

`~/Downloads/piN.dat` (291 kB, 2022-09-30): π N phase shifts. 361 rows, M = 1.078 … 2.878 GeV in steps of
0.005 GeV. Header:

    # M S11 P11 P13 D13 D15 F15 F17 G17 G19 H19 H111 I111 I113 J113 J115 S31 P31 P33 D33 D35 F35 F37 G37 G39 H39 H311 I311 I313 J313 J315

Phase shifts in **radians** (e.g. P33 = 1.5865 rad = 90.9° at 1.233 GeV). P33 is column 18 (0-based, the mass
being column 0). The first digit after the letter is 2·isospin (1 or 3), the second (and third) 2·J.

## 6. P33 phase shift used (M in GeV, δ in rad), 1.078 – 1.748 GeV

Copied from `piN.dat`, so this note does not depend on the file:

```
1.078  0.0000000000
1.083  0.0034906585
1.088  0.0097738438
1.093  0.0181514242
1.098  0.0286233997
1.103  0.0410152374
1.108  0.0555014702
1.113  0.0717330323
1.118  0.0904080553
1.123  0.1111774734
1.128  0.1345648853
1.133  0.1605702912
1.138  0.1895427568
1.143  0.2218313479
1.148  0.2577851305
1.153  0.2975786375
1.158  0.3419100005
1.163  0.3911282854
1.168  0.4457570910
1.173  0.5061454831
1.178  0.5728170605
1.183  0.6461208891
1.188  0.7258824359
1.193  0.8119271680
1.198  0.9039060196
1.203  1.0005972602
1.208  1.1006046263
1.213  1.2021827888
1.218  1.3030628195
1.223  1.4018484552
1.228  1.4967943665
1.233  1.5865042901
1.238  1.6704546271
1.243  1.7481217788
1.248  1.8195057452
1.253  1.8847810592
1.258  1.9446458526
1.263  1.9991001252
1.268  2.0490165418
1.273  2.0947441682
1.278  2.1364575374
1.283  2.1750293138
1.288  2.2104594977
1.293  2.2432716876
1.298  2.2738149495
1.303  2.3022638163
1.308  2.3287928209
1.313  2.3537510292
1.318  2.3773129741
1.323  2.3994786556
1.328  2.4204226067
1.333  2.4403193601
1.338  2.4593434490
1.343  2.4774948732
1.348  2.4949481657
1.353  2.5115287936
1.358  2.5275858227
1.363  2.5431192531
1.368  2.5581290846
1.373  2.5727898504
1.378  2.5869270173
1.383  2.6007151184
1.388  2.6141541536
1.393  2.6272441230
1.398  2.6401595595
1.403  2.6527259301
1.408  2.6651177678
1.413  2.6771605396
1.418  2.6890287785
1.423  2.7008970175
1.428  2.7122416576
1.433  2.7235862977
1.438  2.7347564049
1.443  2.7457519792
1.448  2.7565730206
1.453  2.7672195290
1.458  2.7776915045
1.463  2.7879889471
1.468  2.7981118568
1.473  2.8080602335
1.478  2.8178340773
1.483  2.8276079212
1.488  2.8370326991
1.493  2.8462829442
1.498  2.8553586563
1.503  2.8642598354
1.508  2.8728119488
1.513  2.8813640621
1.518  2.8897416425
1.523  2.8977701571
1.528  2.9057986716
1.533  2.9134781204
1.538  2.9211575691
1.543  2.9284879519
1.548  2.9356438019
1.553  2.9426251189
1.558  2.9494319029
1.563  2.9560641541
1.568  2.9625218723
1.573  2.9688050576
1.578  2.9749137100
1.583  2.9808478295
1.588  2.9866074160
1.593  2.9921924696
1.598  2.9976029903
1.603  3.0028389781
1.608  3.0080749658
1.613  3.0131364206
1.618  3.0180233425
1.623  3.0227357315
1.628  3.0274481205
1.633  3.0319859766
1.638  3.0363492997
1.643  3.0407126228
1.648  3.0449014130
1.653  3.0489156703
1.658  3.0529299276
1.663  3.0569441849
1.668  3.0607839092
1.673  3.0644491007
1.678  3.0682888250
1.683  3.0719540164
1.688  3.0754446749
1.693  3.0789353334
1.698  3.0824259919
1.703  3.0859166505
1.708  3.0892327760
1.713  3.0925489016
1.718  3.0956904943
1.723  3.0990066198
1.728  3.1021482125
1.733  3.1052898051
1.738  3.1084313978
1.743  3.1113984575
1.748  3.1145400502
```
