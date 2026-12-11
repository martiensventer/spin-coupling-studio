# The mathematics of Spin Coupling Studio

This document is a self-contained account of **all** the mathematics the app displays, and a map
from each formula to the function that implements it. The goal is that a reader can confirm the
pictures on screen genuinely correspond to the stated mathematics, and can change any mathematical
detail knowing what it will affect.

Everything here is implemented in one pure module: the `SpinMath` IIFE in
[`index.html`](index.html) (the `<script id="spin-math">` block). That module has **no DOM, no WebGL,
no three.js** — it is the single source of mathematical truth. The drawing code only *reads* what
`SpinMath` produces. The one place the mathematics is duplicated is the GPU density shader
(`DENS_FS`), which re-evaluates the Husimi amplitude per pixel for speed; its line-for-line CPU twin
`densityShaderForm` lives in `SpinMath` precisely so the shader stays checkable.

Notation: a spin `j` is stored as the integer `k = 2j`. `C(k,i)` is the binomial coefficient.
Angles are in radians. `γ = ∠(v,w)` is the angle between the two input directions.

---

## 1. Conventions (read this first)

| Convention | Value |
|---|---|
| A spin-`j` state | a vector in `ℂ^{k+1}`, `k = 2j`, orthonormal basis `e₀…e_k` |
| Basis index ↔ magnetic number | `m = I − k/2` (standard Clebsch–Gordan convention) |
| 3-vectors | plain `[x,y,z]` arrays, unit unless stated; **north pole is +y** |
| UI coordinates | latitude = elevation from the equator, longitude = azimuth about `+y` |
| Angle unit (internal) | radians |
| Coherent states | unit norm |
| Coupled vectors | carry their natural norm `λ = ‖β‖` |

The lat/lon ↔ unit-vector maps are `dirFromLatLon` / `latLonOf`:
```
dirFromLatLon(lat, lon) = [ cos(lat)cos(lon),  sin(lat),  cos(lat)sin(lon) ]   (north pole +y)
```
The Directions panel's **standard Cartesian** read-out relabels the axes z-up and scales by the
vector length `j`; that relabelling is cosmetic and lives in the app (`cartLine`), not in `SpinMath`.

---

## 2. Spin-coherent states — `coherent(k, d)`

The SU(2) spin-coherent ("most classical") state of spin `j = k/2` pointing at unit direction `d`.
With `d` at polar angle `φ` from `+y` and azimuth `θ`, writing `s = sin(φ/2)`, `c = cos(φ/2)`:

```
⟨eᵢ | ψ_d⟩ = √C(k,i) · sⁱ · c^{k−i} · e^{−i·i·θ}        (i = 0 … k)
```

This is the rank-`k` symmetric power of the spinor `(c, s·e^{−iθ})` — the rotation orbit of the
highest-weight state. It is unit norm because `Σᵢ C(k,i) s^{2i} c^{2(k−i)} = (s²+c²)^k = 1`.
**Exact.**

---

## 3. Clebsch–Gordan coupling — `cg`, `cgTable`, `couple`

Tensoring two spins decomposes as `V_a ⊗ V_b ≅ ⊕_c V_c`, with channels
`c ∈ {|a−b|, |a−b|+2, …, a+b}` (`allowedC`).

**Clebsch–Gordan coefficient** `cg(j1,m1,j2,m2,J,M) = ⟨j1 m1, j2 m2 | J M⟩`, the Racah single sum:

```
⟨..|J M⟩ = δ_{M, m1+m2} · √(2J+1) · √[ Δ(j1,j2,J) · (J+M)!(J−M)!(j1−m1)!(j1+m1)!(j2−m2)!(j2+m2)! ]
           · Σ_t (−1)^t / [ t!(j1+j2−J−t)!(j1−m1−t)!(j2+m2−t)!(J−j2+m1+t)!(J−j1−m2+t)! ]
Δ(j1,j2,J) = (j1+j2−J)!(j1−j2+J)!(−j1+j2+J)! / (j1+j2+J+1)!
```

implemented with log-factorials for numerical stability (`logFact`, `binom`). **Exact.**

**Coupled state** in channel `c` — `couple(a,b,c, ψ_v, ψ_w)`:

```
β^(c)_Ic = Σ_{m1+m2 = M}  ⟨j1 m1, j2 m2 | J M⟩ · (ψ_v)_{I1} · (ψ_w)_{I2}
           J = c/2,  M = Ic − c/2,  m1 = I1 − a/2,  m2 = I2 − b/2
```

The channel **weight** is `λ_c = ‖β^(c)‖`, and CG orthonormality gives `Σ_c λ_c² = 1` — shown live as
"Σλ²". `cgTable` caches the nonzero `(I1,I2,Ic,coef)` rows per `(a,b,c)`.

---

## 4. Husimi density — `weights`, `densityAt`, `densityShaderForm`, `maxDensity` (+ the shader)

The colour on every sphere is the **Husimi / Berezin density**

```
ρ_ψ(x) = |⟨ψ_x | ψ⟩|²
```

For a normalised state `ψ = Σ_I (β_I/λ) e_I`, the overlap with the coherent state at `x` (spinor
`(p0, p1)`) is a homogeneous degree-`c` polynomial:

```
⟨ψ_x | ψ⟩ = Σ_{I=0}^{c}  w_I · p0^I · p1^{c−I} ,     w_I = √C(c,I) · β_I / λ
```

The `√C(c,I)` factor is the change from the coupled (Dicke) basis to the coherent-overlap (Bargmann)
basis. `weights` precomputes `w_I`.

- `densityAt(W,d)` — reference evaluation in the `(θ,φ)` parametrisation. Exact; used for the argmax
  search and as test ground truth.
- `densityShaderForm(W,d)` — the **exact recurrence the GPU runs**. It forms the point's spinor
  `(p0,p1)` in whichever of two charts is regular there (`d.y > −0.5` ⇒ `(d.x+i·d.z, 1+d.y)`, else
  `(1−d.y, d.x−i·d.z)`), normalises, then runs Horner `S ← S·p0 + w·p1^k`. **This is the function the
  shader `DENS_FS` must match.** `gpuWeights` lays `w` out for it.
- `maxDensity(W,peak)` — the peak value, used **only** to normalise each sphere's colour ramp to its
  own maximum. *Approximation:* starts from the analytic peak and refines on an 18×36 grid. Peak
  *positions* (the dots) never use this — they use the exact analytic `m` of §5.

Everything after `float t = …` in `DENS_FS` (ramp, contours, red cap, cut plane, lighting) is
presentation only and carries no physics.

---

## 5. The density peak — `peakAlpha`, `peakDir` (proof drawn by `shellConstruction`)

The channel-`c` coupled density peaks at a point `m` in the `v,w` plane. Its angle `α` from `v`
(toward `w`) is

```
α = γ/2 + arcsin( (b−a)/c · sin(γ/2) )
```

Reading: start at the bisector (`γ/2`) and tilt toward the heavier input. Limits: `a=b ⇒ α=γ/2`
(peak on the bisector); the extreme channel `c=|a−b|` puts the peak on an input; as `γ→π` the peak
opens into a constant-height ring. `peakDir` returns it as a unit vector
`m = cos(α)·v + sin(α)·e₂`, where `{v, e₂, n}` is the in-plane frame from `planeFrame`.

Because the shader finds the argmax independently, the drawn dot and the shaded peak coincide **only
if this formula is correct** — a built-in visual check. `shellConstruction` draws the geometric proof
(every channel's peak lies on one line, through `v+w` parallel to the bisector; the parallelogram and
law-of-sines picture) — it illustrates the formula, it does not compute it.

---

## 6. The SL(2,ℂ) boost and the boosted loop state — `boost3`, `boostT`, `boostedState`, `loopImage`

A **boost** toward axis `m` by rapidity `t` is the non-unitary (Lorentz) map `diag(e^{t/2}, e^{−t/2})`
in a frame with `m` at a pole. On the sphere a point at angle `φ` from `m` moves to `φ′` with

```
tan(φ′/2) = e^{−t} · tan(φ/2)
```

and the coherent state there picks up a positive scalar factor (the boosted spinor's norm)

```
f_φ(t) = √( e^{−t} sin²(φ/2) + e^{t} cos²(φ/2) )
```

`boost3(d,m,t)` returns the image direction and `f_φ(t)`. Because the inputs are rank-`a`/`b`
symmetric powers, boosting `v,w` multiplies their coherent states by `f^a`, `f^b` (`boostedState`).

There is a special **antipodalising rapidity** `T` that boosts the input pair until it is antipodal;
then the coupled state is a constant-height (Dicke) **loop state**. For symmetric inputs at `γ`:

```
T = −artanh( cos(γ/2) / D ) ,     D = √( 1 − s² sin²(γ/2) ) ,     s = (b−a)/c
```

The Boost view interpolates (slider `u ∈ [0,1]`) between the loop state (`u=0`, full boost `t=T`) and
the input (`u=1`, `t=0`).

**Boosted loop image + weight function** — `loopImage(a,b,c,v,w,u)`:

- The loop axis is the input-`v` boosted to the antipodal end, `ℓ = B_T^{(m)}(v)`. One finds
  `ℓ·m = (a−b)/c` exactly, so the constant-height loop `σ` — points at angle `φ_σ` from `ℓ` with
  `cos φ_σ = (a−b)/c` — **passes through the peak `m`**.
- At slider `u` the loop is boosted toward `m` by `τ = −u·T`. A loop point `d` at angle `θ` from `m`
  carries weight
  ```
  h = f_θ(τ)^c
  ```
  (the loop reweighted by distance from `m`, peaked at `m`, → Gaussian for large `c`). The drawn image
  point is `B_τ^{(m)}(d)`.

The app maps `h` to the dashed loop's opacity and plots `h(t)` in the inset.

---

## 7. Spin squeezing & metrology — `spinApply`, `meanJ`, `squeezing`, `eigvals3`

Treat the spin-`c/2` coupled state as `N = c` qubits. From the mean spin `⟨J⟩` and the symmetric spin
covariance `Γ_ab = ½⟨J_a J_b + J_b J_a⟩ − ⟨J_a⟩⟨J_b⟩` (`a,b ∈ {x,y,z}`):

```
Kitagawa–Ueda   ξ_S² = 4 · min_⟂ Var(J_⟂) / N          (< 1 ⇒ transverse noise squeezed)
Wineland        ξ_R² = (j/|⟨J⟩|)² · ξ_S²               (< 1 ⇒ beats the standard quantum limit)
Quantum Fisher  F    = 4 · λ_max(Γ) ,   gain F/N        (Heisenberg limit ⇒ F = N²)
```

`min_⟂` is the smaller eigenvalue of `Γ` restricted to the plane ⟂ `⟨J⟩`; the `(j/|⟨J⟩|)²` factor is
the contrast penalty for a shortened mean spin. Implementation: `spinApply` builds `J_x, J_y, J_z`
from `J_z = diag(m)` and the standard ladders `J_±|M⟩ = √(J(J+1) − M(M±1))|M±1⟩` (`m = I − J`), then
`⟨J_a⟩ = ⟨ψ|J_aψ⟩`, `⟨J_a J_b⟩ = ⟨J_aψ|J_bψ⟩`. `eigvals3` is a Jacobi eigensolver for the symmetric
3×3. The results are rotation-invariant scalars, so the exact index↔axis identification is immaterial.

**Closed-form cross-checks** (symmetric case `a=b`, verified to machine precision — see §9):

```
ξ_S² = cos(γ/2)·|⟨J_z⟩| / j ,    ξ_R² = j·cos(γ/2) / |⟨J_z⟩| ,    F = 2|⟨J_z⟩| / cos(γ/2)
```

If `⟨J⟩ ≈ 0` (an equatorial ring, e.g. `γ = π` with `a=b`) the `ξ`'s are undefined and only `F` is
returned. `meanSpinVisual` rotates `⟨J⟩` into the drawing frame for the arrow (calibrated so a coherent
state at axis `e_k` has `⟨J⟩ = j·e_k`).

---

## 8. Symbolic display helpers — `radical`, `ratio`, `piFrac`, `piMult`, `radNum`

These only format numbers for the UI and **never feed back into the physics**. Each searches small
rationals (tolerance `~1e-7`) and returns `null` for non-special values, so the caller shows a decimal.

| Function | Produces |
|---|---|
| `radical(P)` | `√P` as `m√r/…` for `P` a small rational in `[0,1]` (channel weights `λ²`) |
| `ratio(P)` | `P` as `p/q` |
| `piFrac(x)` | `x/π` as `"pπ/q"` (angle read-outs in radian mode) |
| `piMult(x)` | the bare multiple `x/π` as `"p/q"` (what you type when entering a multiple of π) |
| `radNum(r)` | any real `r` as `±(p√s)/(q√t)` when `r²` is a small rational (Cartesian components) |

---

## 9. Verification & invariants

Invariants you can watch or test:

- **`Σ_c λ_c² = 1`** (CG orthonormality) — shown live, and the reason the "All channels" weights sum to 1.
- **`densityAt ≡ densityShaderForm`** at every point — the two density evaluations must agree; the
  second is what the GPU runs, so agreement means the shader is faithful.
- **Peak dot = shaded argmax** — the analytic `m` (§5) must land on the shader's brightest point.
- **`ℓ·m = (a−b)/c`**, and the loop's `ψ=0` point equals `m` — the loop passes through the peak (§6).
- **Closed-form squeezing** at `a=b` (§7) matches `squeezing()` to machine precision; limits
  `ξ_S² ≈ ξ_R² ≈ cos(γ/2)` (small γ), `ξ_S² → 0`, `ξ_R² → 1/(j+1)` (γ→π).

`SpinMath` runs standalone under Node (`module.exports = SpinMath`), so these can be scripted directly
against the functions above.

---

## 10. How to change the mathematics

Everything flows through `SpinMath.derive(state)`, so changes are local:

- **Different density / colouring law** — change `ρ_ψ(x)` in `densityShaderForm` **and** the matching
  recurrence in `DENS_FS` (keep them identical); `densityAt` is the independent check.
- **Different coupling** — replace `cg`/`cgTable` (e.g. a q-deformed or weighted projector); `couple`
  and everything downstream follow automatically.
- **Different peak rule** — change `peakAlpha`; the dot moves, and it will visibly disagree with the
  shaded argmax if the new rule is wrong for the displayed density.
- **Different boost / loop** — change `boost3`, `boostT`, or `loopImage`; the Boost view, the loop
  image, and `h(t)` update together.
- **Another figure of merit** — add it to `squeezing` from `⟨J⟩` and `Γ`, which are already computed.

Keep the rule of thumb: if a quantity is physical, compute it in `SpinMath`; the drawing code should
only read it.
