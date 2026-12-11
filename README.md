# Spin Coupling Studio

An interactive 3-D studio for quantum spin coupling (Clebsch–Gordan fusion). Two spin-coherent states
**ψ_v**, **ψ_w** sit on their spheres; the coupled states **ψ⁽ᶜ⁾** produced by the fusion rule
*V_a ⊗ V_b ≅ ⊕_c V_c* (*c ∈ {|a−b|, …, a+b}*) are rendered live as Husimi densities. Change the angle
between the inputs and everything — channel weights, density peaks, the boost geometry, the squeezing
read-outs — updates instantly.

A single, self-contained HTML file. Only [Three.js](https://threejs.org/) (r128) is loaded from a CDN;
the PDF and GIF encoders are built in. No build step, no install.

## Live demo

**https://martiensventer.github.io/spin-coupling-studio/**

> If it 404s, enable GitHub Pages: **Settings → Pages → Source:** *Deploy from a branch*,
> **Branch:** `main`, **Folder:** `/ (root)`.

## What it shows

- **Input spheres** — the coherent states *v* (|v| = a⁄2) and *w* (|w| = b⁄2) as vectors, with optional
  density shading, the angle γ = ∠(v, w), editable latitude/longitude, and their Cartesian coordinates
  (in exact radical form when possible).
- **Four output views** — *All channels* (every *V_c* side by side), *Shells* (nested at true size, cut
  along the v,w plane), *Focus* (one channel with the geometric peak construction), and *Boost* (the
  SL(2,ℂ) boost interpolating the input ↔ a constant-height loop state, with the boosted loop image and
  its weight function h(t)).
- **Peak markers / uncertainty cap** — the analytic density peak as a dot, and/or a red "cap" over the
  density at the peak; independent toggles.
- **Spin squeezing** — Kitagawa–Ueda ξ²_S, Wineland ξ²_R (with the sub-SQL verdict), the quantum Fisher
  information F and the metrological gain F/N, for the focused channel; plus the mean-spin vector ⟨J⟩.
- **Export** — any view as PNG or PDF (optionally with the text hidden), and the boost as an animated
  GIF or a self-contained HTML player.

## The mathematics is verifiable

All the physics lives in one pure module (`SpinMath`, the `<script id="spin-math">` block in
`index.html`) with no DOM/WebGL dependencies, heavily commented with the exact formulas, their
implementation, and any approximations. **[MATH.md](MATH.md)** restates every formula and maps it to
its function, lists the invariants you can check (Σλ² = 1, the shader matching its CPU twin, the peak
dot landing on the shaded argmax, the closed-form squeezing checks), and explains how to change any
mathematical detail. `SpinMath` also runs standalone under Node, so its functions can be tested
directly.

## Run locally

Open `index.html` in a modern browser (a CDN connection is needed for Three.js), or serve it:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

## License

[MIT](LICENSE).
