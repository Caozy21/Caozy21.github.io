---
title: "AST1440 — Protoplanetary Disk Spirals, Vertical Structure, and Radiative Transfer"
description: "Explains how the scattering surface, grazing angle, and vertical structure shape near-infrared spiral brightness, and connects disk hydrodynamics to synthetic near-infrared and millimeter images."
date: "2026-12-03"
tags: ["AST1440","Protoplanetary disks","Spiral arms","Radiative transfer","Synthetic observations"]
order: 23
draft: false
translation: "AI-assisted English translation"
sourceHash: "22b2fbe11d17656e51a920ee52b4524ef584ab20b4baca4699111e0702e9d9bf"
---

# AST1440 — Protoplanetary Disk Spirals, Vertical Structure, and Radiative Transfer

December 3, 2026 · Presentation and qualifying-exam preparation

**Do bright spiral arms really trace density waves?** Why can an arm with a weaker density perturbation appear brighter in the near infrared?

These notes organize the discussion around the physics, preserving follow-up questions, equations, calculations, results from the papers, and the research workflow. The figures are static redrawings of the teaching illustrations. Where published data were redrawn, the source is identified. PNG versions display in Markdown, and SVGs can be used in slides. Here H is the gas pressure scale height and z_s is the scattering surface height. Chiang & Goldreich use h and H, respectively. Specify whether each opacity κ is defined per dust mass or per total mass. A dust-mass opacity is used with ρ_dust.

## 0. Topic selection and reading map

The [AST1440 course site](https://www.astro.utoronto.ca/~mhvk/AST1440/) provides the course context. The presentation brief calls for a 12–14 minute talk followed by 5–7 minutes of questions, with an emphasis on conveying the physical essence. The first option was thermal relaxation in Spiegel (1957) and its application to disk turbulence in Malygin et al. (2017). The selected topic connects more directly to disk puff-up, density waves, and synthetic observations. The talk is organized around a physical question linking the three papers. Original simulations or derivations are optional.

- [Chiang & Goldreich 1997, ApJ 490, 368](https://arxiv.org/abs/astro-ph/9706042) is the qualifying-exam paper. It treats radiative equilibrium, flaring, the two-layer model, and the spectral energy distribution of passive disks.
- [Juhász et al. 2015, MNRAS 451, 1147](https://arxiv.org/abs/1412.3412) is the main presentation paper. It compares Σ and H perturbations using two-dimensional hydrodynamics, analytic perturbations, and three-dimensional Monte Carlo radiative transfer (MCRT).
- [Dong et al. 2015, ApJL 809, L5](https://arxiv.org/abs/1507.03596) uses three-dimensional hydrodynamics and examines shock heating and synthetic scattered-light images.
- Background includes [Andrews 2020](https://doi.org/10.1146/annurev-astro-031220-010302) and the [RADMC-3D manual](https://www.ita.uni-heidelberg.de/~dullemond/software/radmc-3d/manual_radmc3d/index.html). [Spiegel 1957](https://adsabs.harvard.edu/pdf/1957ApJ...126..202S) and [Malygin et al. 2017](https://arxiv.org/abs/1704.06786) remain possible follow-up reading on thermal diffusion, outside the main presentation.

## 1. What does a telescope measure?

Hydrodynamic simulations give the surface density $\Sigma(r,\phi)=\int\rho\,dz$ or the three-dimensional density, temperature, and velocity. Observations give $I_\nu(x,y)$, the specific intensity or radiative energy per unit projected area, time, frequency, and solid angle. Radiative transfer links the two.

| Observable | Origin | Typical band | Main physical information |
|---|---|---|---|
| Scattered light | Small dust grains redirect starlight | Near-infrared H band, 1.6–1.65 μm | Illumination, surface shape, and dust scattering properties |
| Thermal continuum | Thermal emission by dust | Infrared and ALMA mm/submm | Temperature, dust mass, and opacity |
| Molecular line | Transitions between molecular energy levels | ALMA CO and other lines | Gas temperature, velocity, abundance, and excitation |

In absorption, the photon's energy goes into the material's internal energy. In scattering, the photon changes direction and approximately retains its frequency if the scattering is elastic. A photon may also pass through without interacting. Thermal re-emission follows absorption and emits with a new spectrum.

The mass extinction coefficient is $\kappa_{\rm ext,\nu}=\kappa_{\rm abs,\nu}+\kappa_{\rm scat,\nu}$ in cm²/g. The single-scattering albedo $\omega_\nu=\kappa_{\rm scat,\nu}/\kappa_{\rm ext,\nu}$ is the probability that an interaction is scattering.

Optical depth is the dimensionless extinction accumulated along a path.

$$
\tau_\nu=\int\rho\kappa_{\rm ext,\nu}\,ds,\qquad I_{\nu,\mathrm{direct}}=I_{\nu,0}e^{-\tau_\nu}.
$$

The probability of no interaction is $e^{-\tau}$, and the probability of at least one interaction is $1-e^{-\tau}$. For uniform albedo, the probability the first interaction is absorption is $(1-e^{-\tau})(1-\omega)$, and the probability it is scattering is $(1-e^{-\tau})\omega$. Subsequent interactions determine the final escape probability. At τ=1, 63.2% interact at least once, and at τ=5 the fraction is 99.3%.

![Probability of extinction as optical depth increases](/learning/radiation/disk-spiral-radiative-transfer/10_extinction.png)

For a fixed incident beam, doubling τ from 0.05 to 0.1 raises the interacting fraction from 4.88% to 9.52%. Doubling τ from 5 to 10 raises it from 99.33% to 99.995%, where it is nearly saturated. In the optically thin limit, with fixed illumination, dust properties, and escape conditions, scattered intensity is approximately proportional to dust column density. In the optically thick limit, adding dust does not give a proportional increase in the number of photons available for scattering. Geometry and multiple scattering can still change the observed intensity.

## 2. The scattering surface and two optical depths

![Points of unit optical depth along different stellar rays](/learning/radiation/disk-spiral-radiative-transfer/01_scattering_surface.png)

### 2.1 Where does the integral begin, and why does each ray give 1?

Integrate from the star along the direct, oblique ray to the point of interest.

$$
\tau_{\star,\nu}(r,z)=\int_{\rm star}^{(r,z)}\rho_d\kappa_{\rm ext,\nu}\,ds.
$$

Along a given ray, $d\tau/ds\ge0$. Each ray reaches unit optical depth at its own location, and the set of such points defines an approximate scattering surface. Rays nearer the midplane usually reach τ=1 sooner. Rays at higher elevations may reach it farther out or never reach it. The τ=1 surface is an optical-depth contour, and scattering occurs over a finite range around it.

The scattering surface, the pressure scale height, and the photosphere along the observer's line of sight describe different quantities. For a face-on observer, the vertical optical depth is

$$
\tau_\perp(r,z)=\int_z^\infty \kappa_{\rm ext,\nu}\rho_d(r,z')\,dz'.
$$

### 2.2 Why does starlight penetrate less deeply at a small grazing angle?

The grazing angle α is the angle between the incident ray and the local tangent plane. In a local plane-parallel approximation with negligible radial variation and a nearly vertical normal, $ds=dz/\sin\alpha$. Strictly, dz is the displacement along the local normal.

$$
\tau_\star\simeq\tau_\perp/\sin\alpha,\qquad\tau_\star(z_s)=1\Rightarrow\tau_\perp(z_s)\simeq\sin\alpha.
$$

For α=0.05 rad, τ_star ≈20 τ_perp, so the vertical optical depth at the scattering surface is about 0.05. At fixed density structure, a smaller α moves unit incident optical depth higher into more tenuous gas, while the surface intercepts less starlight. For a global disk, integrate along the actual ray rather than applying this local approximation as an exact result.

### 2.3 What changes when the density increases? (Q1–Q3)

Q1: Doubling the dust density while holding H fixed changes τ_star from 1 to 2 at the original z_s if the entire incident path is scaled. The new unit-optical-depth surface lies higher in more tenuous gas. A density increase limited to part of the path need not double the integral.

Q2: Brightness need not double. Photon interception saturates in optically thick regions, and the intensity also depends on geometry, albedo, scattering angle, and outgoing optical depth.

Q3: In a typical optically thick model, raising H at fixed Σ lifts the scattering surface while reducing the midplane density. The quantitative derivation follows below.

## 3. Geometry, illumination, and flaring in Chiang & Goldreich (1997)

### 3.1 Why can one grazing angle describe a local patch?

For a point source and a given surface point P, the star-to-P ray and local tangent plane determine α(r,φ). In an axisymmetric disk, it depends only on r. Over a small enough patch, the surface is approximately planar and the rays nearly parallel. A finite star requires integrating the incoming contributions over its visible surface.

![Projected area perpendicular to the incident beam](/learning/radiation/disk-spiral-radiative-transfer/02_projected_area.png)

For a surface patch of area A=LW, the area projected perpendicular to the ray is $A\sin\alpha$. In the thin-disk approximation, the stellar flux at distance r is $F_\star=L_\star/(4\pi r^2)$ and the intercepted power is $P=F_\star A\sin\alpha$. It follows that

$$
F_{\rm irr}=F_\star\sin\alpha\simeq \frac{L_\star}{4\pi r^2}\alpha.
$$

With small angles and direct illumination, holding albedo, phase function, viewing projection, and escape probability fixed gives $I_{\rm scat}\propto\alpha/r^2$. For patches with the same r and Σ and grazing angles of 2° and 6°, the ratio is $\sin6^\circ/\sin2^\circ\simeq2.995$, about three. A smaller α gives each photon a longer path while reducing the number intercepted per unit surface area.

### 3.2 Surface geometry

For small slopes and a point source, the tangent makes an angle of about $dz_s/dr$, while the incident ray makes an angle of about $z_s/r$.

$$
\alpha\simeq\frac{dz_s}{dr}-\frac{z_s}{r}=r\frac{d}{dr}\left(\frac{z_s}{r}\right).
$$

For a nonaxisymmetric disk use the radial partial derivative. Exact three-dimensional calculations require the surface normal, distance, and visibility. CG97 Eq. (5) also includes the finite stellar radius term $0.4R_\star/r$.

In the derivation discussed, if $z_s=Ar^\beta$, then $\alpha=A(\beta-1)r^{\beta-1}=(\beta-1)z_s/r$.

![Three radial trends in relative disk thickness](/learning/radiation/disk-spiral-radiative-transfer/04_flaring.png)

For β=1, α=0 and the opening angle is constant, so rays from a point source run parallel to the surface. For β>1, the disk flares and can intercept direct light. For β<1, the surface tilts away from the star and may be shadowed by the inner disk. A negative α indicates unavailable direct irradiation in this model. Determining the actual shadow requires checking the inner surface. The finite size of the star supplies some irradiation even to a flat disk.

### 3.3 Local puff-up and shadowing

![A local surface rise and its shadow](/learning/radiation/disk-spiral-radiative-transfer/03_puff_shadow.png)

Set $z_s=z_{s,0}+\delta z_s$. Then

$$
\delta\alpha=\frac{d\delta z_s}{dr}-\frac{\delta z_s}{r}.
$$

For a perturbation of radial width w ≪ r, the slopes give $|\delta\alpha|\sim\delta z_s/w$. The slope facing the star intercepts more light, and the far slope may lie in shadow. The density peak, surface crest, and intensity peak can occur at different positions.

![Puffed-up surfaces of the same height and different widths](/learning/radiation/disk-spiral-radiative-transfer/13_puff_width.png)

If the temperature doubles, H and z_s both increase by √2 at fixed z_s/H. The brightness response still depends on local slope and shadowing. In the small-angle point-source model, α increases by the same factor if the entire surface profile is scaled uniformly.

## 4. The two-layer model and a self-consistent temperature profile

![Two-layer disk](/learning/radiation/disk-spiral-radiative-transfer/05_two_layer.png)

A passive disk is heated mainly by stellar irradiation, with internal sources such as viscosity neglected. Surface dust directly absorbs starlight and re-emits in the infrared, roughly half outward and half inward for ideal isotropic emission. The interior is heated mainly by this reprocessed radiation. The surface dust is also hotter because absorption at short wavelengths and emission at long wavelengths have different efficiencies. Radiative equilibrium balances absorbed and emitted power. Radiative reprocessing changes the spectrum of the absorbed energy.

Where the interior is optically thick to its thermal radiation, adopt a gray approximation and a fixed fraction of reprocessed radiation.

$$
T^4\propto\alpha r^{-2}.
$$

Set $z_s=\eta H$ with η fixed, about 4 in CG's approximation but variable in more detailed models. Neglecting the finite stellar term for a flared power-law disk gives $\alpha\propto H/r$. For a vertically isothermal ideal gas, $c_s\propto T^{1/2}$ and $\Omega_K\propto r^{-3/2}$, so

$$
H=c_s/\Omega_K\propto T^{1/2}r^{3/2},\quad \alpha\propto T^{1/2}r^{1/2}.
$$

Substitution gives $T^4\propto T^{1/2}r^{-3/2}\Rightarrow T^{7/2}\propto r^{-3/2}$, and hence

$$
\boxed{T\propto r^{-3/7}},\qquad\boxed{H/r\propto r^{2/7}}.
$$

CG97 Eqs. (14a–b) give this scaling from about 0.4 to 84 AU in their specific model, where their H denotes the photosphere height. The temperature is nearly constant from 84 to 209 AU and follows a different power law farther out. The paper also studies the spectral energy distribution (SED). The surface layer contributes strongly to shorter-wavelength thermal infrared emission and can produce dust emission features in a face-on view. Detailed SED integration is outside the main presentation.

For $T\propto r^{-q}$, the discussed derivation correctly gives $H\propto r^{(3-q)/2}$ and $H/r\propto r^{(1-q)/2}$. At fixed z_s/H, flaring requires q<1.

![Temperature scalings for different irradiation geometries](/learning/radiation/disk-spiral-radiative-transfer/06_temperature_scalings.png)

A flat disk with a finite-sized star has α∝r⁻¹ and T∝r⁻³/⁴. A constant α gives T∝r⁻¹/². Self-consistent flaring gives T∝r⁻³/⁷. The figure normalizes all curves to 300 K at 1 AU for comparison. Geometry sets illumination, illumination sets temperature, and temperature sets pressure support and geometry. A thicker disk does not guarantee a larger α at every point.

## 5. Where does the Gaussian vertical density profile come from?

Assume a geometrically thin disk with z≪r, stellar gravity dominating over disk self-gravity, no vertical acceleration, and a vertically isothermal ideal gas. The vertical gravity is $g_z=-GM_\star z/(r^2+z^2)^{3/2}\simeq-\Omega_K^2z$, where $\Omega_K^2=GM_\star/r^3$.

Vertical force balance gives $-dP/dz+\rho g_z=0$. The isothermal equation of state is $P=\rho c_s^2$ with $c_s^2=k_BT/(\mu m_p)$.

$$
c_s^2\frac{d\rho}{dz}=-\rho\Omega_K^2z,\quad \frac{d\rho}{\rho}=-\frac{\Omega_K^2}{c_s^2}z\,dz.
$$

Integrate from the midplane.

$$
\ln(\rho/\rho_0)=-\frac{\Omega_K^2z^2}{2c_s^2},\quad H\equiv c_s/\Omega_K,\quad\rho=\rho_0e^{-z^2/(2H^2)}.
$$

Use the surface density definition and the standard Gaussian integral.

$$
\Sigma=\int_{-\infty}^{\infty}\rho(z)dz=\rho_0H\int_{-\infty}^{\infty}e^{-u^2/2}du=\sqrt{2\pi}H\rho_0.
$$

This gives $\boxed{\rho(z)=\Sigma/(\sqrt{2\pi}H)\,e^{-z^2/(2H^2)}}$. Integrating to infinity normalizes the thin-disk Gaussian model. Real disks can deviate from it at high altitude. Using the same H for dust requires small, well-coupled grains.

![Mass conservation at fixed surface density](/learning/radiation/disk-spiral-radiative-transfer/09_mass_conservation.png)

If H changes at fixed Σ, mass conservation requires $\rho_0\propto H^{-1}$. Raising temperature by a factor of four correctly gives twice H and half the midplane density. At the original physical height z=4H, the local density ratio is $\frac12 e^6\simeq202$. This ratio applies to density. Real shocks can depart from vertical hydrostatic equilibrium, so their dynamic three-dimensional structure can deviate from a Gaussian.

## 6. Why is the response to H stronger than to Σ in Juhász (2015)?

![Gaussian profiles](/learning/radiation/disk-spiral-radiative-transfer/07_gaussian_profiles.png)

In test A, increase the surface density to $\Sigma'=(1+\epsilon_\Sigma)\Sigma$ at fixed H. The ratio $\rho'/\rho=1+\epsilon_\Sigma$ is the same at every height.

In test B, increase the scale height to $H'=(1+\epsilon_H)H$ at fixed Σ and divide the two Gaussian profiles.

$$
\frac{\rho'}{\rho}=\frac{H}{H'}\exp\left(\frac{z^2}{2H^2}-\frac{z^2}{2H'^2}\right)=\frac{1}{1+\epsilon_H}\exp\left[\frac{z^2}{2H^2}\left(1-\frac{1}{(1+\epsilon_H)^2}\right)\right].
$$

This is Juhász §4.2.2, Eq. (6). H enters the exponential, while Σ enters only the prefactor. Evaluate the density at the same physical height, using the original height coordinate rather than holding the new z/H' fixed.

![Density ratio for scale-height perturbations](/learning/radiation/disk-spiral-radiative-transfer/08_density_ratio.png)

| z/H₀ | Σ+20% | H+20% |
|---:|---:|---:|
| 0 | 1.20 | 0.833 |
| 1 | 1.20 | 0.971 |
| 2 | 1.20 | 1.535 |
| 3 | 1.20 | 3.296 |
| 4 | 1.20 | 9.604 |
| 5 | 1.20 | 37.98 |

The paper gives an estimate of about eight. Direct substitution under the assumptions above gives about 9.6, so an order of magnitude is an appropriate description. The last digits in the earlier calculations were recomputed from the formula for consistency. This is a density ratio. The brightness requires radiative transfer.

For small perturbations, take $\ln\rho=\ln\Sigma-\ln H-z^2/(2H^2)-\ln(2\pi)/2$ and differentiate at fixed z.

$$
\boxed{\frac{\delta\rho}{\rho}\simeq\frac{\delta\Sigma}{\Sigma}+[(z/H)^2-1]\frac{\delta H}{H}}.
$$

At z=4H, the linear response coefficient for H is 15. At high altitude even a seemingly small ε_H can require the exact finite-perturbation formula. Use it for the 20% example.

### 6.1 An analytic model for the scattering surface height

Use a local plane-parallel slab with fixed α and opacity.

$$
\tau_\star(z)\simeq\frac{\kappa}{\sin\alpha}\int_z^\infty\rho(z')dz'=\frac{\kappa\Sigma}{2\sin\alpha}\operatorname{erfc}\left(\frac{z}{\sqrt2H}\right).
$$

The complementary error function $\operatorname{erfc}(x)=2/\sqrt\pi\int_x^\infty e^{-u^2}du$ gives the Gaussian tail integral. Set τ=1.

$$
\operatorname{erfc}(z_s/(\sqrt2H))=2\sin\alpha/(\kappa\Sigma).
$$

Increasing Σ moves z_s upward into the rapidly falling Gaussian tail. At fixed α, Σ, and κ, increasing H leaves z_s/H unchanged, so z_s scales with H. In a self-consistent model, α can also change. This simplified derivation illustrates the effect considered in the paper's full three-dimensional radiative transfer.

### 6.2 Quantitative results and the PSF

In [Juhász Figure 4, arXiv PDF page 7](https://arxiv.org/pdf/1412.3412#page=7), panels a–d on the left vary Σ and panels e–h on the right vary H. At 140 pc and a Gaussian PSF of 0.06 arcsec, the model requires a perturbation of about δΣ/Σ=3.5 (total Σ increased by a factor of 4.5) or δH/H=0.22 (total H increased by a factor of 1.22) to make the spirals visible. These thresholds are specific to the model. The authors use the H band at 1.65 μm, full Stokes and PI=√(Q²+U²), 700 pixels across 250 AU, and i=10°. They use 1.6×10⁸ photon packets for the thermal calculation and 6×10⁷ for the H band. The hydrodynamic simulation uses FARGO, and RADMC-3D is applied after analytic or two-dimensional density reconstruction.

![PSF](/learning/radiation/disk-spiral-radiative-transfer/16_psf.png)

The point spread function (PSF) describes how a point source is imaged. Finite resolution dilutes the contrast of a narrow spiral. At 140 pc, 0.06″ corresponds to 8.4 AU. Figures 5 and 6 can help interpret the profiles and resolution. Prioritize Figure 4 in the talk.

## 7. Why does the near infrared trace scattered light and the ALMA continuum trace thermal emission?

Wien's displacement law is $\lambda_{\max}T=2898\ \mu\mathrm m\,\mathrm K$ for the peak of B_λ. A 4000 K star peaks at 0.72 μm, a 1000 K inner disk at 2.9 μm, and a 30 K outer disk at 96.6 μm. Outer-disk near-infrared light mainly comes from scattering of stellar photons, even when the dust itself is cold.

![Planck spectra](/learning/radiation/disk-spiral-radiative-transfer/11_planck_spectra.png)

The Planck function is $B_\nu=2h\nu^3/c^2\,[e^{h\nu/(k_BT)}-1]^{-1}$, with $x=h\nu/k_BT=hc/(\lambda k_BT)$. For x≫1 the Wien tail is exponentially suppressed. For x≪1 the Rayleigh–Jeans limit gives $B_\nu\simeq2\nu^2 k_BT/c^2$. ALMA is a millimeter and submillimeter interferometer. Common observing wavelengths are about 1.3 mm in Band 6 and 0.87–0.88 mm in Band 7.

| Wavelength | hc/(λk_B) | x at 30 K |
|---|---:|---:|
| 1.6 μm | 8992 K | 299.7 |
| 100 μm | 144 K | 4.80 |
| 0.87 mm | 16.5 K | 0.55 |
| 1.0 mm | 14.4 K | 0.48 |
| 1.3 mm | 11.1 K | 0.37 |

The photon temperature scale does not impose a minimum temperature for emission. A 30 K disk peaks in the far infrared, and ALMA samples its long-wavelength tail. The Rayleigh–Jeans approximation still has appreciable error at x≈0.4–0.5. The inner disk can emit thermally in the near infrared, and dust self-scattering can be significant at millimeter wavelengths. The star is relatively faint in the millimeter, whereas dust throughout the disk can emit.

Near-infrared scattering can occur deep in the disk, where the surface layers have already strongly attenuated direct starlight. The millimeter opacity is generally lower. An optically thin line of sight samples the full dust column, while an optically thick one hides deeper layers. Grains of different sizes can have different spatial distributions.

### 7.1 Thermal emission and multiband degeneracies

For an isothermal medium with pure absorption and thermal emission and no background, the formal solution is $I_\nu=B_\nu(T)(1-e^{-\tau_\nu})$. In the optically thin, face-on limit, $I_\nu\simeq\kappa_{\rm abs,\nu}\Sigma_d B_\nu(T_d)$. In the Rayleigh–Jeans limit this becomes $I_\nu\propto\kappa_{\rm abs,\nu}\Sigma_dT_d$. Inferring mass requires independent constraints on temperature and opacity.

A spiral bright in the near infrared but inconspicuous in the millimeter can favor an H perturbation, although the interpretation is degenerate. Increasing H by 20% requires a 44% temperature increase in this model rather than √1.2−1. If dust and gas are thermally coupled and the Rayleigh–Jeans limit holds, the millimeter emission can brighten by 44% even at fixed Σ. Use the Planck ratio for an exact comparison. Juhász Figure 8 uses 880 μm and matches the 0.06″ PSF. The dust temperature in the H-perturbation model is multiplied by $(1+\delta H/H)^2$ before ray tracing. At comparable near-infrared contrast, the millimeter feature is weaker. See [Figure 8, PDF page 10](https://arxiv.org/pdf/1412.3412#page=10). Temperature, dust trapping and settling, scattering, optical depth, sensitivity, and resolution all affect the interpretation.

![Conceptual comparison of the near-infrared and millimeter views](/learning/radiation/disk-spiral-radiative-transfer/17_multiband_toy.png)

## 8. From density waves to three-dimensional puff-up in Dong (2015)

The planet's gravity perturbs the gas and launches inner and outer spiral density waves. A nonlinear compressive wave can steepen into a shock. The thermal mass $M_{\rm th}=M_\star(H/r)^3$ characterizes the competition between planetary gravity and gas pressure. For M_p≳M_th, the wave can shock within a few H. Smaller planets can also drive shocks farther away.

![Equation of state and the vertical response to a shock](/learning/radiation/disk-spiral-radiative-transfer/15_shock_puff.png)

In a locally isothermal model, $P=c_s^2(r)\rho$, the temperature is prescribed, and shock heat is not retained. In an adiabatic model, $P=(\gamma-1)\rho u$, with u the internal energy per unit mass and no explicit heat loss. Shocks can irreversibly convert kinetic energy into internal energy and produce entropy. Adiabatic gas can change temperature and, across a shock, entropy. Thermal pressure resists compression, which can reduce Σ contrast while enhancing vertical structure. Hydraulic effects may also contribute. Vertical hydrostatic equilibrium can fail near the shock.

Section 2 reports an Athena++ three-dimensional spherical grid of 256×128×688, with r=15–150 AU, θ=π/2±0.6, and φ=0–2π. The model uses T∝r⁻¹/², Σ∝r⁻¹, H/r=0.1 at 50 AU, α_SS=10⁻⁴, γ=1.4, planets of 1 or 6 M_J, and orbital radii of 50 or 125 AU. The MCRT uses the Whitney et al. (2013) code in the H band at 1.6 μm. Here α_SS denotes the viscosity parameter, distinct from the grazing angle.

![Redrawn comparison from Dong Table 1](/learning/radiation/disk-spiral-radiative-transfer/14_dong_table1.png)

In Table 1, compare 1ISO50 and 1ADI50 for the primary outer arm of a 1 M_J planet at 50 AU. The peak Σ enhancement is 49% versus 28%, while peak brightness contrast after convolution is 10% versus 20%. The density and brightness contrasts are measured against their respective backgrounds. The 1 M_J outer arm is generally difficult to detect, whereas the 6 M_J models can be more conspicuous. Inner and outer arms have different geometry and visibility. The result applies to these models.

See [Figure 1, PDF page 13](https://arxiv.org/pdf/1507.03596#page=13) and [Figure 2, PDF page 14](https://arxiv.org/pdf/1507.03596#page=14) for the density, unconvolved polarized intensity, and PSF-convolved images.

The three papers connect a planet-driven wave to shock heating and vertical motion, then to atmospheric density and scattering geometry. Those changes set how much starlight is intercepted and how bright the arm appears. Temperature, density, and brightness peaks can be offset.

## 9. From Athena++ to synthetic observations

![workflow](/learning/radiation/disk-spiral-radiative-transfer/20_workflow.png)

With sufficient resources, choose three-dimensional hydrodynamics to resolve the vertical shock motion self-consistently. Scattering and thermal maps can also be made from two-dimensional simulations after reconstructing their vertical structure. If the three-dimensional density is known, no separate H is needed for reconstruction. Radiative transfer still needs a dust model, dust temperature, stellar spectrum, absorption and scattering opacities, phase function, and viewing geometry. A simple model for small dust grains is $\rho_d=0.01\rho_g$. Millimeter grains need not be well mixed with the gas. The expression $T_g=\mu m_p P/(k_B\rho_g)$ requires physical units, and the gas and dust temperatures can differ.

### 9.1 The radiative transfer equation and photon paths

$$
\frac{dI_\nu}{ds}=-\rho_d\kappa_{\rm ext,\nu}I_\nu+j_{\rm therm,\nu}+j_{\rm scat,\nu}.
$$

The coefficient $\alpha_\nu=\rho_d\kappa_{\rm ext,\nu}$ gives extinction per unit length and uses a different α from the grazing angle. The thermal emissivity is $j_{\rm therm}=\rho_d\kappa_{\rm abs,\nu}B_\nu(T_d)$. Integrate the scattering source over all incident directions.

$$
j_{\rm scat}(\mathbf n)=\rho_d\kappa_{\rm scat,\nu}\int_{4\pi}p_\nu(\mathbf n',\mathbf n)I_\nu(\mathbf n')d\Omega'.
$$

The phase function p is normalized over outgoing solid angle. Polarization requires Stokes parameters and a scattering matrix. The scalar equation illustrates the physics. Scattering is nonlocal because the radiation at a point depends on other positions and directions.

![Incident and outgoing paths for scattering, alongside thermal emission](/learning/radiation/disk-spiral-radiative-transfer/12_two_paths.png)

For direct point-source illumination and single scattering,

$$
dI_{\nu,\rm scat}=\frac{L_{\star,\nu}}{4\pi d^2}e^{-\tau_\star}\rho_d\kappa_{\rm scat,\nu}p_\nu(\theta)e^{-\tau_{\rm obs}}ds_{\rm LOS}.
$$

The distance d runs from the star to the scattering point. The angle θ is between the incident and outgoing directions. Compute τ_star and τ_obs along their respective paths. The image is formed along the observer's line of sight.

With known temperature and the scattering source term omitted, the direct thermal contribution is

$$
I_{\nu,\rm therm}=\int_{\rm LOS}\rho_d\kappa_{\rm abs,\nu}B_\nu(T_d)e^{-\tau_{\rm obs}}ds.
$$

If scattering is ignored entirely, use absorption optical depth for τ_obs. For thermal photons that reach the observer without further scattering, use extinction optical depth. Thermal emission is usually isotropic. Stellar heating is already included in T_d, so an extra e⁻τ_star factor is unnecessary. **Ray trace both bands along the same viewing direction. The line of sight is perpendicular to the disk only in a face-on view.** Inclination changes the outgoing path and scattering angle.

### 9.2 Monte Carlo radiative transfer (MCRT)

MCRT uses many photon packets to estimate the nonlocal radiation field. Sample the free-path optical depth with a uniform variate ξ∈(0,1). Since $P(\tau_{event}>\tau)=e^{-\tau}$, inversion gives $\tau_{event}=-\ln\xi$. In a uniform medium, $s=-\ln\xi/(\rho_d\kappa_{ext})$. In an inhomogeneous medium, integrate across grid cells until this optical depth is reached. Compare a separate uniform draw with the albedo to choose scattering or absorption, and sample the scattered direction from the phase function. Absorbed energy enters the thermal balance. Depending on the algorithm, a packet can be re-emitted.

![Random paths of photon packets](/learning/radiation/disk-spiral-radiative-transfer/18_monte_carlo.png)

![Anisotropic scattering phase functions](/learning/radiation/disk-spiral-radiative-transfer/19_phase_function.png)

The Henyey–Greenstein function is one example of anisotropic scattering, with g=⟨cos θ⟩. Scattering is isotropic at g=0, preferentially forward at g>0, and preferentially backward at g<0. The standard form is $p(\theta)=(1-g^2)/[4\pi(1+g^2-2g\cos\theta)^{3/2}]$. Each curve in the figure is normalized to its own peak for display. Real dust polarization can be treated with a full Mie scattering matrix.

### 9.3 Dust temperature and ray tracing

For pure radiative equilibrium, neglect additional heating such as gas–dust energy exchange.

$$
4\pi\int\kappa_{\rm abs,\nu}J_\nu d\nu=4\pi\int\kappa_{\rm abs,\nu}B_\nu(T_d)d\nu.
$$

The mean intensity is $J_\nu=(4\pi)^{-1}\int I_\nu d\Omega$. The two sides are absorbed and emitted power per unit dust mass. If shock heating matters, pure radiative-equilibrium postprocessing may omit the contribution of the heated gas. Assess gas–dust thermal coupling or specify a physically consistent T_d. Postprocessing leaves the hydrodynamic snapshot unchanged.

In ray tracing, each pixel corresponds to a line of sight. Chain the formal solutions for segments with piecewise constant coefficients.

$$
I_{\rm out}=I_{\rm in}e^{-\Delta\tau}+S_\nu(1-e^{-\Delta\tau}),\qquad S_\nu=j_\nu/\alpha_\nu.
$$

MCRT supplies temperatures and scattering source terms, and ray tracing yields pixel intensities. The details can vary by implementation.

### 9.4 Practical RADMC-3D workflow

The same hydrodynamic snapshot can generate both near-infrared and millimeter images without rerunning the hydrodynamics. Compute each image from the wavelength-dependent opacities and source functions that determine which mechanism dominates. Small and millimeter-size grains can be modeled separately.

Read rho and press from the `.athdf` file, convert to cgs, and handle coordinates, cell ordering, and AMR consistently. Required inputs include `amr_grid.inp`, `dust_density.inp`, `stars.inp`, `dustopac.inp`, `dustkappa_*.inp` or `dustkapscatmat_*.inp`, `wavelength_micron.inp`, and `radmc3d.inp`. Configure the full scattering matrix and scattering mode for Stokes output.

```bash
radmc3d mctherm
radmc3d image lambda 1.65 incl 0 npix 512 sizeau 300 stokes nostar
mv image.out image_NIR.out
radmc3d image lambda 1300 incl 0 npix 512 sizeau 300 noline
mv image.out image_ALMA.out
```

`mctherm` computes `dust_temperature.dat`. The dust temperature for one physical model can be reused at different imaging wavelengths, while the scattering field changes with wavelength. `incl 0` specifies face-on viewing. `lambda` is in microns. `nostar` removes the direct stellar image, `noline` disables lines, and `stokes` outputs I, Q, U, and V. The commands are illustrative and were not tested on a real snapshot. Line imaging also requires velocities, molecular abundances, and level populations with an LTE or non-LTE treatment. See the [official imaging documentation](https://www.ita.uni-heidelberg.de/~dullemond/software/radmc-3d/manual_radmc3d/imagesspectra.html).

For the near infrared, consider the PSF, coronagraph, and noise. A full ALMA simulation includes uv sampling, noise, and image reconstruction, for example with CASA. A Gaussian beam approximates this response. For multiband comparisons, match spatial resolution and account for sensitivity and calibration.

## 10. Presentation and qualifying-exam self-test

The 13-minute presentation starts with observed spirals and the physical question, then compares the near infrared and millimeter. It covers the optical surface and α, the Gaussian density response, Juhász Figure 4, Dong's three-dimensional models, the multiband comparison in Figure 8, and the MCRT workflow before the summary. A separate presentation ZIP contains the detailed English script and backup material. The following are practice questions written for these notes.

1. **What is the difference between a scattering surface and a pressure scale height?** The former is approximately the locus of unit stellar-ray extinction optical depth; the latter characterizes the vertical pressure-supported gas distribution.
2. **Why does doubling the density not necessarily double scattered light?** In optically thick regions the intercepted beam is already nearly fully extinguished. Additional dust changes the optical surface, illumination and escape probabilities rather than proportionally adding incident photons.
3. **Why does scale height matter so much?** For a Gaussian atmosphere, at fixed z the logarithmic response to H is (z/H)^2−1. A small increase in H can strongly increase high-altitude density and move the optical surface.
4. **Why can adiabatic spirals be brighter despite smaller density contrast?** Shock heating and three-dimensional motions can enhance vertical structure, increasing intercepted starlight. Surface density and scattered brightness are not equivalent.
5. **Does ALMA directly trace dust mass?** Only approximately in optically thin emission with known opacity and temperature; scattering, optical depth, dust distribution and instrument response may complicate inference.
6. **Why not use only 2D hydro?** A prescribed Gaussian vertical reconstruction misses non-hydrostatic shock motions and thermal effects. It can still be useful for controlled tests.
7. **How are synthetic observations made?** Map a snapshot to dust densities and opacities, define radiation sources, solve dust temperatures and scattering sources, ray trace along the chosen LOS at each wavelength, and apply instrument response.
8. **Which optical depth defines the optical surface?** The stellar incident path, not the vertical LOS; both are needed to predict scattered intensity.
9. **Why can an optically thick disk be bright in scattered light?** Its upper atmosphere intercepts starlight while outgoing scattered photons may escape along a much shorter optical path.
10. **What assumptions give the 3/7 temperature power law?** Passive irradiation, flared point-source geometry, fixed optical-to-pressure height ratio, vertical hydrostatic equilibrium, and thermal optical thickness of the interior.

## 11. Essential equations and physical conclusions

| Equation | Conditions or interpretation |
|---|---|
| τ=∫ρκds, I_dir=I₀e⁻τ | Extinction of direct light along the specified path |
| κ_ext=κ_abs+κ_scat, ω=κ_scat/κ_ext | Outcome of a single interaction |
| τ_star(z_s)≈1 | Approximate definition of the scattering surface |
| τ_star≈τ_perp/sin α | Local plane-parallel slab |
| α≈dz_s/dr−z_s/r | Small slopes and a point source, with a separate correction for finite stellar size |
| F_irr≈L★α/(4πr²) | Direct illumination at small α |
| H=c_s/Ω_K | Thin, vertically isothermal disk in hydrostatic equilibrium |
| ρ=Σ/(√(2π)H) exp(−z²/2H²) | Gaussian profile normalized to conserve mass |
| δρ/ρ≈δΣ/Σ+[(z/H)²−1]δH/H | Small perturbations at fixed physical z |
| T∝r⁻³/⁷, H/r∝r²/⁷ | The relevant passive-disk region in the CG model |
| I_mm≈κ_absΣ_d Bν(T_d) | Optically thin face-on view with scattering neglected |
| τ_event=−ln ξ | Exponential sampling of the free-path optical depth |
| dI/ds=−α_ν I+j_therm+j_scat | Scalar radiative transfer |

**Three takeaways.** Bright spirals do not necessarily trace strong density waves. Vertical structure changes stellar illumination. Multi-wavelength radiative transfer connects hydro to what is actually observed.

## 12. Verification and scope

The paper texts were checked for CG97 Eqs. (14a–b), Juhász Figures 4 and 8 and the model setup, and Dong Table 1 and Section 2. The relevant CG97 PDF pages were inspected. Attempts to download or capture the Juhász and Dong PDF figures failed, so the notes link directly to the originals. The connections to RL are topical: Chapter 1 covers specific intensity, transfer, thermal radiation, and scattering, and Chapter 2 covers polarization. Earlier RL page and equation numbers were not checked individually for this package. No RL problems were assigned. The teaching illustrations are static redrawings of the earlier interactive material. These notes cover the main topics of the discussion in a thematic order. The original Spiegel option appears as background to the topic selection.
