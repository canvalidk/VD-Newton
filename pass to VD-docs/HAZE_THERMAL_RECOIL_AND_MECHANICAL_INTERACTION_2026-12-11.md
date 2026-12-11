# Haze, thermal recoil and mechanical interaction

**Discussion record · 11 December 2026 · VD Newton**

A warm solid is alone in a vacuum. It emits one photon to the right. The solid recoils to the left. Take the solid as the object whose motion we are describing.

**What, if anything, has just earned a place on its list of mechanical interactions?**

Can first asked why a solid with zero explicit contribution could still “wiggle”. Then came a question about light itself. Does a photon emit blackbody radiation? A lone, freely propagating photon in vacuum does not emit blackbody radiation. A population of photons in thermal equilibrium can itself constitute blackbody radiation. A warm solid can lose internal energy by emitting photons. Each photon carries momentum. [Photon gas and thermal equilibrium](https://webapps.ps.uci.edu/~cyu/p224/LectureNotes/lecture4/lecture4.pdf)

The calculation below tells us how much the solid's motion might vary. Can's correction tells us why even a perfect calculation would leave the opening question unsettled.

## 1. The correction that governs the example

> But ultimately haze, in at least any given possible inputs and conditions is by definition not a contribution.

Can's correction concerns the meanings of the two winter words, *haze* and *contribution*. For fixed inputs and conditions they have distinct roles by definition. The earlier suggestion that resolving thermal recoil would turn a piece of haze into a contribution is withdrawn. **There is no such operation inside the VD.**

The installed Force-Sum entries give

$$
\mathbf F_{\mathrm{net}}=\mathbf H+\mathbf C_0,\qquad
\mathbf H=\mathbf F_{\mathrm{net}}-\mathbf C_0,\qquad
\mathbf H\in S.
$$

P-FS1–3 relate values. In particular, P-FS2 gives $\mathbf C_0=\mathbf F_{\mathrm{net}}-\mathbf H$. P-FS4 requires an independently supplied set of admissible vectors for the combined influence of unnamed interactions in this account. Subtraction can tell us the **required value** of haze. It supplies no acting-object, no activation condition and no entitlement to count a mechanical interaction. Even if $\mathbf H$ and $\mathbf C_0$ both evaluate to the zero vector, their definitions remain distinct.

Three situations can give the appearance of a conversion.

| What changed? | What can follow? |
|---|---|
| The required precision or significance level | The investigator may bring different inputs and modelling conditions to the VD. Comparing the resulting accounts is an external step. How significance governs that step remains open. |
| An expected force was measured | If the mechanical interaction was already established, the measurement can determine a previously unknown value. That member already occupied its place. |
| The conditions under which an acting-object can act changed, or evidence about them arrived | Apply the activation condition to the facts now given. Distinguish a change in eligibility from a change in our knowledge of eligibility. Neither is a transfer out of haze. |

For example, measuring zero force in an attached relaxed spring is consistent with an eligible spring. Measuring a nonzero residual on a body gives no warrant by itself for introducing a spring. The [entry-writing guide](https://github.com/canvalidk/VD-Newton/blob/697cb9de0fff4ca08e7b3aa0bb73884a74d6b34d/04_entry_design_guides/vd_entry_writing_best_practices_handle_residual.md#L243-L281) separates applicability of the model, eligibility of the acting-object and evaluation of its force.

This corrects how to read the language of “promotion” in the [November discussion, §4](https://github.com/canvalidk/VD-docs/blob/dff7227f5fc61b8a28ba7c2a9c831388beeb549e/inbox/route_to_haze_regress_and_expansion_direction_2026-11-11.md#L214-L240). We can compare two descriptions of one scene. No individual constituent of $\mathbf H$ has been identified by that comparison. The [September distinction between named and unnamed influences](https://github.com/canvalidk/VD-docs/blob/dff7227f5fc61b8a28ba7c2a9c831388beeb549e/Newton-analysis/_dscn_haze/HAZE_AND_THE_LANGUAGE_OF_APPROXIMATION_2026-09-13.md#L59-L74) matters here too. A named mechanical interaction can have an uncertain value, even one modelled statistically. Randomness decides neither membership nor eligibility.

## 2. One photon gives three different zeros

For one emitted photon of frequency $\nu$ travelling in direction $\hat{\mathbf n}$, momentum conservation gives the solid an impulse

$$
\mathbf J=-\frac{h\nu}{c}\hat{\mathbf n}.
$$

Suppose exactly one such photon is emitted in the interval. We know the frequency and have no preferred direction in the emitter's initial rest frame. Under isotropy,

$$
\mathbb E[\mathbf J]=\mathbf 0,\qquad
\|\mathbf J\|=\frac{h\nu}{c},\qquad
\mathbb E[J_x^2]=\frac13\left(\frac{h\nu}{c}\right)^2.
$$

**The mean impulse is zero. Zero is an impossible outcome.** Every possible vector lies on the surface of a sphere of positive radius. This conclusion uses the information that exactly one photon was emitted. If we allow no emissions or several cancelling emissions, zero becomes possible.

To connect this to the VD, suppose the coarse account has an empty list. Here are the three senses of zero from the [September haze record, §10](https://github.com/canvalidk/VD-docs/blob/dff7227f5fc61b8a28ba7c2a9c831388beeb549e/Newton-analysis/_dscn_haze/NML3_HAZE_AND_THE_LOGIC_OF_NEWTONIAN_FORCE_ACCOUNTS_2026-09-10.md#L261-L288) in one experiment.

- **Exact zero.** If the explicit list is empty, its sum $\mathbf C_0$ is exactly zero.
- **Zero expectation.** Repeating the isotropic one-photon preparation gives a vector mean of zero.
- **Zero at the reported resolution.** An instrument may report no discernible velocity change even though every emission transfers momentum.

The sphere of possible impulses belongs to the one-photon model. Its units are newton seconds. Calling it the P-FS4 set $S$ would silently change both the quantity and what the set is supposed to cover.

## 3. What the radiation papers give us

### Einstein's molecule

Einstein first obtains Planck's radiation law by balancing transitions. He then asks whether the same hypotheses give the right mechanical behaviour of molecules in a radiation bath. On one axis, over a short time $\tau$, his molecule ends with momentum

$$
Mv-Rv\tau+\Delta.
$$

The bath produces systematic drag $-Rv$ and a fluctuating impulse $\Delta$. In equilibrium, to the order retained in the calculation,

$$
\frac{\mathbb E[\Delta^2]}{\tau}=2Rk_BT.
$$

Here $R$ is the drag coefficient and $T$ the bath temperature. This is a way to check the strength of fluctuations against a separately determined drag coefficient and temperature. Einstein's final observation is particularly close to the haze problem. A small momentum exchange may be safely neglected in many practical calculations and still be essential to the consistency of the theory. His bath calculation includes absorption and emission. A hot body radiating into cold empty space requires its own calculation. [Einstein, §§4–7, especially equations 12 and 22–25 and pp. 76–77](https://www.rle.mit.edu/cua_pub/8.421_S16/Papers/Einstein%201917.pdf#page=4). The editor dates the first printing to 1916 and the journal publication to 1917.

### Chang's sphere

For a dielectric sphere small compared with thermal wavelengths, Chang and colleagues model the sphere as a dipole. In their approximation the material response varies little across the thermal spectrum. Absorption depends on the environment temperature $T_e$ and emission on the internal temperature $T_i$. For independent isotropic kicks, retaining just these two processes,

$$
\begin{aligned}
\text{Mean radiative power into the sphere}
    &\propto V(T_e^5-T_i^5),\\
\text{Rate of growth of one-axis impulse variance}
    &\propto V(T_e^6+T_i^6).
\end{aligned}
$$

The difference between subtraction and addition is the point. Absorbing and emitting equal amounts of energy cancels the net heat transfer. Squaring the momentum kicks removes their signs, and independence removes the cross terms. At $T_e=T_i>0$ the net mean heat flow vanishes while the two sources of recoil noise add. The second line describes the kicks alone. In equilibrium drag can balance their effect on the momentum distribution.

The different powers of temperature also have a simple origin. To compute power, weight the photon rate by the energy of one photon. To compute the variance rate, weight it by the square of one component of photon momentum. These powers apply to this small-sphere model. Using the surface-area law for a macroscopic black body would change the calculation. [Chang et al., Appendix B, B3–B4](https://arxiv.org/pdf/0909.1548#page=14) and [Appendix E.2, E6](https://arxiv.org/pdf/0909.1548#page=19).

### Other routes into the same physics

[Hackermüller et al. (2004)](https://www.nature.com/articles/nature02276) observed loss of matter-wave interference when hot molecules emitted radiation. That experiment concerns decoherence. It did not measure the trajectory spread calculated below. [Schäfer, Stickler and Hornberger (2024)](https://journals.aps.org/prresearch/abstract/10.1103/PhysRevResearch.6.043307) developed the theory for dielectric particles of general shape and size, including rotation. This opens a further question for Newton. Could rotational noise reveal an exchange that a centre-of-mass trajectory alone would miss? [Nimmrichter et al. (2025), p. 8](https://repositum.tuwien.at/bitstream/20.500.12708/223769/1/Nimmrichter-2025-Physical%20Review%20Letters-vor.pdf#page=8) use recoil diffusion in assessing a proposed nanoparticle diffraction experiment.

## 4. How far could the solid move?

Keep emission alone. Imagine releasing the sphere and comparing its centre with the straight trajectory from the same initial position and velocity. Assume negligible mass change, no trap, negligible damping, independent isotropic emissions and effectively constant internal temperature. We are borrowing the emission model from Chang's trapped-sphere calculation and working out a separate drift experiment. The numbers are predictions under these assumptions.

Let $J_x(t)$ be the accumulated recoil impulse on one axis and $q$ its variance per unit time. With zero conditional mean for each future increment, $J_x(t)$ is a candidate for the **martingale** discussed in September. Given the history so far, its expected future value is its present value. It can wander farther from zero as time passes.

For constant $q$, independent increments give $\operatorname{Var}J_x(t)=qt$. For a sphere of mass $m$ the root mean square (RMS) effects are

$$
\begin{aligned}
\operatorname{rms}(\overline F_x)&=\sqrt{q/\tau},\\
\operatorname{rms}(\delta v_x)&=\sqrt{q\tau}/m,\\
\operatorname{rms}(\delta x)&=\sqrt{q\tau^3/3}/m.
\end{aligned}
$$

Here $\overline F_x=J_x(\tau)/\tau$ is the recoil force averaged over the interval. A kick at time $s$ affects position for the remaining time $\tau-s$. This gives the factor $\int_0^\tau(\tau-s)^2\,ds=\tau^3/3$ in the position variance. Two opposite kicks separated in time can restore the original velocity and leave a permanent displacement.

Take a radius of $50\,\mathrm{nm}$, density $2{,}000\,\mathrm{kg/m^3}$, internal temperature $300\,\mathrm K$ and the illustrative dielectric loss factor $0.1$ defined below. The mass is $1.05\times10^{-18}\,\mathrm{kg}$. The model predicts about $9.13$ million emitted photons per second.

| Elapsed time | RMS interval-average recoil force along one axis | RMS displacement along that axis |
|---:|---:|---:|
| 1 ms | $3.30\times10^{-24}\,\mathrm N$ | 1.82 pm |
| 10 ms | $1.04\times10^{-24}\,\mathrm N$ | 57.6 pm |
| 100 ms | $3.30\times10^{-25}\,\mathrm N$ | 1.82 nm |
| 1 s | $1.04\times10^{-25}\,\mathrm N$ | 57.6 nm |

**A longer observation can make the average force look smaller and the position discrepancy larger.** A question about position therefore needs its own duration and accuracy requirement. For example, a 1 nm RMS position requirement is met at 10 ms and missed at 100 ms in this model. This is a statement about repeated trials. It gives no guarantee for any single trial. For longer runs one must also check cooling and any extra momentum exchange needed to maintain the temperature.

## 5. What can be tested against Force-Sum?

### A bound and a distribution answer different questions

There is a simple bound available without assuming random directions. If independent information guarantees that at most $E_{\max}$ of energy leaves as photons during $\tau$, summing the magnitudes of the photon momenta gives

$$
\|\mathbf J_{\mathrm{em}}\|\le E_{\max}/c,\qquad
\|\overline{\mathbf F}_{\mathrm{em}}\|\le E_{\max}/(c\tau).
$$

This bounds the emission impulse and its interval-average force. Mean emitted power alone cannot supply that guarantee. Neither this bound nor the RMS table bounds the instantaneous force or covers other unnamed influences. Using either in P-FS4 requires a reason why it controls the quantity the question asks about and the aggregate the account leaves unnamed.

For a constant-mass body, an interval version of the P-FS3 check would compare

$$
m[\mathbf v(\tau)-\mathbf v(0)]-\int_0^\tau\mathbf C_0(t)\,dt
$$

with the admissible **impulses** obtained from the allowed haze histories. This is an integrated consequence where the force description applies. Ideal instantaneous kicks require an impulse description at the event. K12 already restricts acceleration to times when the derivative exists. Whether Newton needs an explicit impulse entry for this purpose remains open.

### A possible detection experiment

The [September MFP1 brief, §§4–6](https://github.com/canvalidk/VD-docs/blob/dff7227f5fc61b8a28ba7c2a9c831388beeb549e/Newton-analysis/_dscn_haze/MFP1_DETECTION_WITH_HAZE_INVESTIGATION_BRIEF_2026-09-11.md) asks when the remaining information can no longer be explained by haze. The [November baseball example, §6](https://github.com/canvalidk/VD-docs/blob/dff7227f5fc61b8a28ba7c2a9c831388beeb549e/inbox/route_to_haze_regress_and_expansion_direction_2026-11-11.md#L259-L336) asks what counts as reproducible structure. Thermal recoil gives the two discussions a common test.

1. Prepare otherwise comparable spheres at two internal temperatures. Keep the environment fixed. Specify the observation interval, measurement uncertainty, included influences, admissible residual and decision rule before observing the motion.
2. Compare repeated displacements from the predicted trajectories. Look at both the mean and the variance. Check changes in preparation, gas collisions, cooling, optical forces and detector noise that could also alter the spread.
3. In the constant-response emission model, doubling $T_i$ multiplies the variance due to emission by 64 and its RMS effect by 8. The mean can stay zero throughout. The total observed variance need not obey that ratio.

Thus **the reproducible feature could be the spread itself**. Evidence for a nonzero effect, evidence that a specified allowance fails and evidence identifying a particular mechanical interaction are three different conclusions. A hard set alone says nothing about relative frequencies inside the set. To test a predicted spread one must also supply a statistical claim. The investigator's significance level and the practical position tolerance do different jobs. How they enter the VD from outside remains open.

## 6. The one-photon question for Newton I, II and III

Return to the warm solid. Before emission, during emission and after emission are different intervals. We can also draw the system boundary around the solid alone or around the solid together with the escaping radiation.

- **Newton I.** An empty list gives $\mathbf C_0=\mathbf 0$. Can calls such a particle *null* in that account. The converse fails because explicit forces can cancel. For a null material particle P-FS1 gives $\mathbf F_{\mathrm{net}}=\mathbf H$. Freedom is a separate premise. Does E6 license calling the solid free through an emission event merely because there was no incident radiation? What evidence would establish freedom during the intervals on either side? A free photon and a free material particle must both exhibit uniform motion in an inertial frame.
- **Newton II.** The recoil of the material body can be described by its momentum change. The material mass entry gives no licence to divide by a photon's zero rest mass. Which time resolution lets us represent the body's recoil by a force in newtons?
- **Newton III and mechanical closure.** With no external exchange, the outgoing radiation carries the momentum lost by the solid. Conservation for the enlarged system is a check. It does not yet exhibit a pair of simultaneous Newtonian forces. What would qualify as the other participant under E11? What would establish its activation condition and the reciprocal effect?

The comparison with a photon first suggested the research direction. It establishes no universal rule that massless particles cannot be deflected. The enduring question is simpler. **If we know exactly how much momentum the solid lost, what further information would establish a mechanical interaction and identify the other participant?**

## Calculation check and open discrepancy

For reproducibility, let $V=4\pi r^3/3$, $m=\rho V$ and $\chi=\operatorname{Im}[(\varepsilon-1)/(\varepsilon+2)]$. Use $\chi=0.1$ across the thermal band for this example. A real material may require its measured frequency dependence. Summing Chang B3 over both polarizations and using the emission temperature gives the photon rate per angular frequency

$$
\frac{d\Gamma}{d\omega}=
\frac{3V\chi}{\pi^2c^3}
\frac{\omega^3}{\exp(\hbar\omega/k_BT_i)-1}.
$$

Integrating $\hbar\omega\,d\Gamma$ reproduces B4 and gives $1.45\times10^{-13}\,\mathrm W$ of mean emitted power. The one-axis variance rate uses Einstein's angular factor of one third,

$$
q=\int_0^\infty \frac13\left(\frac{\hbar\omega}{c}\right)^2
  \frac{d\Gamma}{d\omega}\,d\omega
=\frac{8\pi^4}{63}\frac{V\chi(k_BT_i)^6}{c^5\hbar^4}
\simeq 1.09\times10^{-50}\,\mathrm{N^2\,s}.
$$

This agrees with the isotropic small-sphere limit of [Schäfer et al., C1](https://arxiv.org/pdf/2407.01215#page=11), taking each imaginary polarizability eigenvalue to be $3\varepsilon_0 V\chi$. The table uses that result. Here $q$ is the growth rate of the variance itself. A diffusion coefficient defined by $\operatorname{Var}J_x=2Dt$ would be $D=q/2$.

One check remains unresolved. Using the adjacent-level rates printed below Chang E6, the oscillator gains energy at $\hbar\omega_m\gamma_{\mathrm{bb}}$ per unit time. Equating this to the independent-kick heating rate $q/(2m)$ gives $q=2m\hbar\omega_m\gamma_{\mathrm{bb}}$. With E6 as printed in the 2009 preprint and emission alone, this gives **half** the variance rate above. Both calculations give the same temperature powers. The source of the discrepancy has not been settled.

## Provenance and handoff

Discussion requested by Can on 11 December 2026. The fixed-input distinction in §1 is Can's correction. The interval calculation develops the discussion. The energy bound and suggested experiment are further deductions made while writing this record. The experiment has not been performed. No new entry, mechanical classification of emission or statistical definition of haze is adopted here.

- **VD-Newton at `697cb9de0fff4ca08e7b3aa0bb73884a74d6b34d`.** [Design 3 entries K12, E2–E11 and P-FS1–4](https://github.com/canvalidk/VD-Newton/blob/697cb9de0fff4ca08e7b3aa0bb73884a74d6b34d/09_design_3/newton_design_3.py#L75-L198), the entry-writing guide linked in §1 and the [companion record on null particles and Newton I](https://github.com/canvalidk/VD-Newton/blob/697cb9de0fff4ca08e7b3aa0bb73884a74d6b34d/pass%20to%20VD-docs/HAZE_NULL_PARTICLES_AND_NEWTON_I_2026-12-11.md).
- **VD-docs at `dff7227f5fc61b8a28ba7c2a9c831388beeb549e`.** The September haze discussions and November inbox record linked above, plus the [12 November account of list construction and the stopping rule](https://github.com/canvalidk/VD-docs/blob/dff7227f5fc61b8a28ba7c2a9c831388beeb549e/inbox/how_the_list_works_contribution_recursion_2026-11-12.md#L93-L250). The November inbox records give earlier reasoning. Can's clarification here governs the interpretation of any apparent conversion between the two winter words.

**Submission status at writing.** Staged in VD-Newton under `pass to VD-docs/` for the VD-docs haze discussion at `Newton-analysis/_dscn_haze/`. Managed intake pending.
