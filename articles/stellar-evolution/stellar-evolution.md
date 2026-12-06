---
title: "Stellar & Binary Evolution"
summary: "How do dying giant stars shed their envelopes, forge compact binaries, and power luminous red novae? Discover our radiation-hydrodynamic simulations of common envelope evolution and 3D AGB binary wind mass transfer."
tags: []
draft: false
---

# Stellar & Binary Evolution

Binary star interactions shape the demographics of compact binaries, Type Ia supernovae, and gravitational-wave sources. My stellar astrophysics research connects **first-principles radiation hydrodynamics (RHD)** and **realistic equations of state (EOS)** to time-domain transients and *Gaia* binary demographics.

---

## 1. Common Envelope Evolution & Luminous Red Novae

Common envelope evolution (CEE) is a pivotal yet poorly understood phase of binary evolution. Using the RHD code `Guangqi` with complete hydrogen and helium recombination physics, we demonstrated a **radiation-pressure driving mechanism**: near the recombination front (H<sup>+</sup> + e<sup>−</sup> → H), bound-free and free-free opacity lowers the local effective Eddington luminosity so that radiation force overcomes gravity and accelerates the envelope outward ([Chen & Ivanova 2024](https://arxiv.org/abs/2402.05686); [Chen 2026](https://arxiv.org/abs/2510.14173)).

<div class="not-prose my-6">
  <div class="flex flex-col md:flex-row items-center gap-3 w-full">
    <div style="flex: 1.1129 1 0%; min-width: 0;">
      <img src="./ceeschematic.png" alt="CEE radiation-pressure driving schematic" class="w-full h-auto block rounded-md" />
    </div>
    <div style="flex: 1.3636 1 0%; min-width: 0;">
      <video src="./ejecta.mp4" controls autoplay loop muted playsinline class="w-full h-auto block rounded-md"></video>
    </div>
    <div style="flex: 1.3560 1 0%; min-width: 0;">
      <img src="./etazeta.png" alt="Ejection efficiency eta vs zeta" class="w-full h-auto block rounded-md" />
    </div>
  </div>
  <p class="text-sm text-muted-foreground mt-2 text-center">
    <b>Left:</b> Schematic of the radiation-pressure-driven common envelope and LRN model (Chen & Ivanova 2024; Chen 2026). <b>Middle:</b> Ejecta evolution from a 1D RHD fit to AT 2025abao (Chen et al. 2026). <b>Right:</b> Envelope ejection efficiency (<i>η</i>) vs. total-to-binding energy ratio (<i>ζ = E<sub>tot</sub> / |E<sub>bind</sub>|</i>) across mass-loss rates from 1D RHD simulations (Chen 2026).
  </p>
</div>

<h3 id="at2025abao" class="scroll-mt-4">Case Study: M31 Luminous Red Nova AT 2025abao</h3>

<div class="grid grid-cols-1 md:grid-cols-12 gap-6 items-start my-6">
  <div class="not-prose md:col-span-6 flex flex-col gap-2">
    <div>
      <img src="./abao2025whole.png" alt="Multi-wavelength light curve of AT 2025abao from quiescent to eruption" class="rounded-md w-full" />
      <p class="text-xs leading-snug text-muted-foreground mt-1">
        <b>Multi-wavelength light curve of AT 2025abao</b> spanning 2004–2026 across its quiescent, seven-year precursor (plus several months in 2025 observed by WFST), pre-outburst dip, and eruption phases (<a href="https://arxiv.org/abs/2611.23470" target="_blank" rel="noopener noreferrer" class="underline hover:text-foreground">Karambelkar et al. 2026</a>).
      </p>
    </div>
    <div>
      <video src="./inspiral.mp4" controls autoplay loop muted playsinline class="rounded-md w-full"></video>
      <p class="text-xs leading-snug text-muted-foreground mt-1">
        <b>Precursor:</b> Animation of the slowly brightening precursor spanning observations from 2017 to 2025, in which a 1.4 <i>M</i><sub>☉</sub> companion star gradually spirals inward through an increasingly dense AGB wind and transfers angular momentum to the outflow (Chen et al. 2026).
      </p>
    </div>
    <div>
      <img src="./radial_evolution.png" alt="Radial evolution of AT 2025abao" class="rounded-md w-full" />
      <p class="text-xs leading-snug text-muted-foreground mt-1">
        <b>Common Envelope Evolution and Eruption:</b> 1D <code>MESA</code> CEE evolution of the 6.9 <i>M</i><sub>☉</sub> AGB primary + 1.4 <i>M</i><sub>☉</sub> companion, showing density, centrifugal-to-gravity ratio, radial velocity, temperature, opacity, and radiative-to-convective luminosity (Chen et al. 2026).
      </p>
    </div>
    <div>
      <img src="./enegetics.png" alt="Kippenhahn and energy budget" class="rounded-md w-full" />
      <p class="text-xs leading-snug text-muted-foreground mt-1">
        <b>Left:</b> The energy differences between the average from day 180 to 200 and the CEE initial state across six decomposed components. <b>Right:</b> Kippenhahn density diagram showing envelope expansion and ~1.1 <i>M</i><sub>☉</sub> mass loss (Chen et al. 2026).
      </p>
    </div>
    <div>
      <img src="./combine_rtl.png" alt="Combined radius, temperature, and luminosity evolution" class="rounded-md w-full" />
      <p class="text-xs leading-snug text-muted-foreground mt-1">
        <b>Spectral Energy Distribution Evolution:</b> Comparison of observed blackbody radius <i>R</i><sub>bb</sub>, effective temperature <i>T</i><sub>eff</sub>, and bolometric luminosity <i>L</i> with <code>RADMC-3D</code> post-processed low-speed (blue) and high-speed (red) <code>Guangqi</code> RHD models (Chen et al. 2026).
      </p>
    </div>
  </div>

  <div class="md:col-span-6 space-y-3 text-sm sm:text-base leading-relaxed [&>p:first-child]:!mt-0">
    <p class="!mt-0" style="margin-top: 0;">
      Applying our self-consistent framework to <b>AT 2025abao</b> in M31 (<a href="https://arxiv.org/abs/2610.05769" target="_blank" rel="noopener noreferrer">Chen et al. 2026</a>), we modeled the full evolutionary sequence from its seven-year infrared precursor to its luminous red nova (LRN) outburst and spectral energy distribution (SED):
    </p>
    <ul class="space-y-12 [&>li:not(:last-child)]:!mb-12">
      <li><b>Observational Overview:</b> Multi-survey observations (<a href="https://arxiv.org/abs/2611.23470" target="_blank" rel="noopener noreferrer">Karambelkar et al. 2026</a>; <a href="https://arxiv.org/abs/2602.13678" target="_blank" rel="noopener noreferrer">Reguitti et al. 2026</a>) trace AT 2025abao in M31 from a quiescent ~7 <i>M</i><sub>☉</sub> early-AGB progenitor (<i>R</i> ≈ 350 <i>R</i><sub>☉</sub>, <i>L</i> ≈ 1.8 × 10<sup>4</sup> <i>L</i><sub>☉</sub>, <i>T</i><sub>eff</sub> ≈ 3650 K) with a dense wind (~10<sup>−5</sup> <i>M</i><sub>☉</sub> yr<sup>−1</sup>) and no variability before 2018. Between 2018 and 2025, it exhibited a seven-year optical and infrared brightening precursor (WNTR23bzdiq/WTP19aalzlk) powered by a companion spiraling inward. Just before eruption, the source underwent a ~180–200 day pre-outburst dimming, followed by a rapid ~5 mag <i>r</i>-band outburst reaching a ~90-day plateau (3–4 × 10<sup>39</sup> erg s<sup>−1</sup>) with ~900 km s<sup>−1</sup> Hα FWHM.</li>
      <li><b>Wind Precursor (2018–2025):</b> A ~1.4 <i>M</i><sub>☉</sub> main-sequence companion spiraled slowly inward through the dense wind of a ~6.9 <i>M</i><sub>☉</sub> AGB primary (from ~480 to 380 <i>R</i><sub>☉</sub>). Gravitational drag dissipated orbital energy in the optically thin wind, powering the gradual brightening from ~17,000 to ~50,000 <i>L</i><sub>☉</sub>.</li>
      <li><b>CEE Spiral-In &amp; Pre-Outburst Dimming:</b> Once the companion entered the AGB envelope (~380 <i>R</i><sub>☉</sub>), rapid orbital decay in our <code>MESA</code> 1D CEE model lasted ~170 days before settling into an eccentric orbit from ~180 days onward (ongoing inspiral without merger). Decomposing the energy budget into six components shows that the released <b>orbital gravitational potential energy</b> and envelope internal energy are converted primarily into lifting the envelope (envelope gravitational potential energy <i>Φ</i><sub>env</sub>), kinetic energy, and envelope rotational energy via angular-momentum transfer. Because the levitated envelope consumes most of this converted energy, the excess energy radiated away during the ~200-day plunge-in is only ~1.5 × 10<sup>45</sup> erg—an average excess luminosity of only <b>~22,000 <i>L</i><sub>☉</sub></b> (totaling <b>~39,000 <i>L</i><sub>☉</sub></b>), lower than the peak wind-drag heating luminosity during the precursor. Combined with dust obscuration and reddening, this produces the observed <b>dimming prior to the outburst</b>.</li>
      <li><b>Outburst Onset &amp; Radiation-Driven Ejecta:</b> When the companion-induced shock broke out at the surface around ~240 days after the CEE begins, it launched 0.92–1.1 <i>M</i><sub>☉</sub> of ejecta (predicted independently by <code>Guangqi</code> and <code>MESA</code>; ~1.25 × 10<sup>47</sup> erg), driving a rapid ~5 mag <i>r</i>-band rise and ~90-day plateau at 3–4 × 10<sup>39</sup> erg s<sup>−1</sup>. Modeled with <code>Guangqi</code> and Bayesian optimization, radiation-pressure gradients accelerate sub-escape material until ~0.57 <i>M</i><sub>☉</sub> escapes.</li>
      <li><b>H<sup>−</sup> Reddening, H Scattering &amp; SED Evolution:</b> Post-processing with <code>RADMC-3D</code> shows that the deeply embedded hydrogen recombination front (<i>T</i> ≈ 6000 K) acts as the photon-emitting sphere. Outward photons are scattered by H and H<sub>2</sub> and absorbed by broad-band <b>H<sup>−</sup></b> (<i>λ</i> &lt; 1.6 μm) and molecular opacity, reprocessing radiation to longer wavelengths, reddening the emergent SED, and matching the observed <i>R</i><sub>bb</sub>, <i>T</i><sub>eff</sub>, and bolometric luminosity <i>L</i>.</li>
    </ul>
  </div>
</div>

### Multi-Dimensional CEE, Viewing Angle & Future Directions

<div class="flex flex-col md:flex-row gap-6 items-center my-6">
  <div class="w-full md:w-1/2 max-w-sm shrink-0">
    <img src="./ceeschematic2d.png" alt="2D CEE schematic showing polar jets, slow ejecta, and viewing angle effects" class="rounded-md w-full" />
  </div>
  <div class="flex-1 space-y-3 text-sm sm:text-base leading-relaxed">
    <p>
      In realistic multi-dimensional CEE, <b>viewing angle matters</b>: fast (and MHD) jets may emerge along the polar direction, whereas slow ejecta with speeds comparable to the surface escape velocity contribute the majority of the light-curve energy, together with possible collisions with pre-existing circumstellar material (CSM).
    </p>
    <p>
      Looking ahead, motivated by compact neutron-star and pulsar binaries discovered by <b>FAST</b>, we are extending <code>Guangqi</code> to 2D/3D RHD with anisotropic radiation transport, rotation, and convection, and developing AI-assisted progenitor inference agents for <b>LSST</b>, <b>WFST</b>, <b>Roman</b>, and <b>JWST</b>.
    </p>
  </div>
</div>

---

## 2. Wind-Roche-Lobe Overflow and AGB Mass Transfer

In asymptotic-giant-branch (AGB) binaries, stellar pulsations drive slow, dust-laden winds (∼10–20 km s<sup>−1</sup>) whose morphology and mass-transfer efficiency depend sensitively on the binary separation ([Chen et al. 2017](https://arxiv.org/abs/1702.06160); [Chen et al. 2018](https://arxiv.org/abs/1705.01998); [Chen et al. 2020](https://arxiv.org/abs/1910.08027)):

- **Small binary separation (Circumbinary Disks &amp; WRLOF):** When the companion orbits close to the AGB dust-formation zone, the system enters **wind-Roche-lobe overflow (WRLOF)**. The companion's gravity deflects the slow wind toward the orbital plane, increasing the equatorial optical depth (<i>τ</i>) and shielding the gas from outward radiative acceleration. As a result, high-angular-momentum ejecta remain gravitationally bound and form a **circumbinary disk** (as observed in **AR Puppis** and **L<sub>2</sub> Puppis**), boosting mass-transfer efficiency onto the secondary by up to a factor of ∼8 over standard Bondi–Hoyle–Lyttleton (BHL) accretion.
- **Large binary separation (Spiral Outflows &amp; BHL Accretion):** When the binary separation is wide, the dust-driven wind accelerates past escape velocity before encountering the companion, transitioning to **BHL accretion** and sculpting large-scale **spiral outflows** (as seen in **LL Pegasi** and **R Sculptoris**).
- **Orbital Bifurcation &amp; *Gaia* Period Gap:** By tracking the balance of mass loss, mass transfer, and angular-momentum loss, our 3D RHD models predict an **orbital bifurcation point** separating shrinking and widening binaries—a physical mechanism directly relevant to the [*Gaia* DR3 600–800 day orbital period gap](https://www.alphaxiv.org/pdf/2309.15143) in evolved low-mass binaries.

<div class="grid grid-cols-2 sm:grid-cols-4 gap-1 my-6">
  <div class="flex flex-col">
    <img src="./ARPupI.png" alt="AR Puppis" class="w-full h-44 object-cover rounded-xs" />
    <p class="text-xs text-muted-foreground mt-1 text-center">AR Puppis (Ertel et al. 2019)</p>
  </div>
  <div class="flex flex-col">
    <img src="./L2PupV.png" alt="L2 Puppis" class="w-full h-44 object-cover rounded-xs" />
    <p class="text-xs text-muted-foreground mt-1 text-center">L2 Puppis (Kervella et al. 2015)</p>
  </div>
  <div class="flex flex-col">
    <img src="./LLPegasi.jpg" alt="LL Pegasi" class="w-full h-44 object-cover rounded-xs" />
    <p class="text-xs text-muted-foreground mt-1 text-center">LL Pegasi (Kim et al. 2017)</p>
  </div>
  <div class="flex flex-col">
    <img src="./Rsculptoris.jpg" alt="R Sculptoris" class="w-full h-44 object-cover rounded-xs" />
    <p class="text-xs text-muted-foreground mt-1 text-center">R Sculptoris (Maercker et al. 2012)</p>
  </div>
</div>

<div class="flex flex-col gap-6 my-6">
  <div class="grid grid-cols-1 md:grid-cols-2 gap-6 items-center">
    <video src="./3aupseudodensity.mp4" controls autoplay loop muted playsinline class="rounded-md w-full"></video>
    <div class="text-sm sm:text-base leading-relaxed">
      <p>
        Example of circumbinary disk formation at 3 AU in an AGB binary system, where slow wind material remains gravitationally bound near the orbital plane and forms a rotationally supported disk (<a href="https://arxiv.org/abs/1702.06160" target="_blank" rel="noopener noreferrer">Chen et al. 2017</a>).
      </p>
    </div>
  </div>

  <div class="grid grid-cols-1 md:grid-cols-2 gap-6 items-center">
    <video src="./a66.mp4" controls autoplay loop muted playsinline class="rounded-md w-full"></video>
    <div class="text-sm sm:text-base leading-relaxed">
      <p>
        3D radiation-hydrodynamic AGB binary simulation at 6.6 AU separation, illustrating wind-Roche-lobe overflow, spiral outflow morphology, and mass transfer (<a href="https://arxiv.org/abs/1910.08027" target="_blank" rel="noopener noreferrer">Chen et al. 2020</a>).
      </p>
    </div>
  </div>
</div>
