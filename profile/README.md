<p align="center">
  <a href="https://dispersion.app">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dispersion-app/.github/main/assets/banner-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dispersion-app/.github/main/assets/banner-light.svg" />
      <img alt="Dispersion — Probability-first golf caddie and course atlas" src="https://raw.githubusercontent.com/dispersion-app/.github/main/assets/banner-dark.svg" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <strong>Probability-first golf shot dispersion, on-course caddie, LiDAR green reader &amp; course atlas.</strong><br/>
  <a href="https://dispersion.app">Website</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/orgs/dispersion-app/repositories">Repositories</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/dispersion-app/.github/blob/main/SECURITY.md">Security</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/dispersion-app/.github/blob/main/CONTRIBUTING.md">Contributing</a>
</p>

---

### What we build

Golfers rarely miss because they don't know their average 7-iron yardage — they miss because single-number averages hide dispersion, hazards, wind, elevation, and short-side risk. **Dispersion** models real bivariate shot patterns locally on iPhone, iPad, and Apple Watch, paired with an iPhone-first satellite course mapper and Pro LiDAR green/lie slope tools.

### Open-Source Ecosystem

While our core iOS/watchOS app and cloud infrastructure remain private, we open-source the foundational math and open hardware/data specifications so golfers, researchers, and makers can inspect, test, and build alongside us:

| Repository | License | Description |
| :--- | :---: | :--- |
| [`dispersion-math`](https://github.com/dispersion-app/dispersion-math) | MIT | Zero-dependency Swift + TypeScript bivariate Gaussian golf shot dispersion probability library with shared numerical parity vectors |
| [`course-atlas-spec`](https://github.com/dispersion-app/course-atlas-spec) | MIT | Open JSON Schema for versioned golf course GeoJSON bundles &amp; open BLE club grip sensor advertising protocol (`D15P0001`) |

### Principles

* **Local-first ownership** — Your bag, sessions, rounds, and mapped courses work 100% offline.
* **Honest math** — Probability, dispersion σ, expected strokes, and proximity baselines — transparent and verifiable.
* **Accessible native craft** — Color-blind-safe palettes everywhere, 120fps Apple Maps metal rendering, and zero clutter.
