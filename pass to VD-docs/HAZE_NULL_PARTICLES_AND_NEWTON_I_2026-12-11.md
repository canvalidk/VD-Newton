# Haze, null particles and Newton I

**Discussion record · 11 December 2026 · VD Newton**

> Why did I call it a null particle instead of a free particle?

Can asked this while working out what the index zero means in the Interaction law. Imagine a material object with no interactions listed against it. We have finished the sum before adding a single force.

**The empty sum fixes the explicit contribution at zero. Haze is still there.** If we knew independently that the particle was free, Newton I would tell us how it must move in an inertial frame. What does the empty list alone give us?

## 1. What the first index tells us

Fix one material object, one inertial frame and one force account. Let $N$ count the interactions included explicitly. Number them from $0$ through $N-1$. Write $\mathbf f_n$ for the force of member $n$ on this object and $\mathbf C_n$ for the contribution remaining after the first $n$ members have been taken out. In particular, $\mathbf C_0$ is the **whole** explicit contribution.

The proposed zero-based convention makes $N$ the first index with no member. That makes the difference between an absent force and a zero force visible at the very first index.

| Explicit forces along one axis, in newtons | $N$ | $f_0$ | $C_0$ |
|---|---:|---:|---:|
| Empty list | 0 | No such member | 0 |
| One attached spring at its relaxed length | 1 | 0 | 0 |
| The same spring and a pull of $+2$ | 2 | 0 | $+2$ |
| Two opposing pulls of $+2$ and $-2$ | 2 | $+2$ | 0 |

In the first row $N=0$ and there is no first force. In the second, $N=1$ and $f_0=0$. They give the same sum. An interaction whose force is still unknown also occupies its index.

In general,

$$
\mathbf C_n \ne \mathbf 0 \quad\Longrightarrow\quad N>n.
$$

Some member at index $n$ or later must supply a nonzero force. For example, with zero haze a net force of $5\,\mathrm N$ to the right requires at least one interaction. If there is exactly one, it supplies all $5\,\mathrm N$. In the other direction, cancellation can leave $\mathbf C_n=\mathbf 0$ with members still to come.

## 2. Null is a statement about an account

Can proposed **null particle** for a material particle with $\mathbf C_0=\mathbf 0$. The qualification matters. We can ask whether a particle is null *in this account, at this instant or throughout this interval*. A different choice of which interactions to represent explicitly can change the answer.

For instance, suppose two small influences cancel. An account that names both has zero explicit contribution. If a coarser description identifies only one and independently justifies leaving the other unnamed, its explicit contribution can be nonzero even though the motion is unchanged. Once an interaction has been named in a fixed account, leaving its value unevaluated does not move it into haze.

Stationarity is a separate question. A particle instantaneously at rest has $\mathbf v=\mathbf 0$ in the chosen frame. At a turning point it can have zero velocity and nonzero acceleration. Conversely, a particle with zero acceleration throughout an interval can travel at constant nonzero velocity. The equation $\mathbf f_0=\mathbf 0$ concerns the first member alone.

## 3. What haze protects

The installed Force-Sum entries give the net force and the independent restriction on haze. For a material object of positive inertial mass $m$, Newton II then gives

$$
\mathbf F_{\mathrm{net}}=\mathbf H+\mathbf C_0,\qquad
\mathbf H\in S,\qquad
\mathbf a=\frac{\mathbf F_{\mathrm{net}}}{m}.
$$

For a null particle this reduces to

$$
\boxed{\mathbf F_{\mathrm{net}}=\mathbf H,\qquad
       \mathbf a=\frac{\mathbf H}{m}.}
$$

This is where Can's image of a solid that can still “wiggle” enters. With nothing on the list, a small change of velocity can still be consistent with the account. A changing direction of acceleration is possible if the allowance admits the corresponding history of haze. The allowance alone predicts no particular wiggle, randomness or zero mean.

Take a $2\,\mathrm{kg}$ body with an empty list. Suppose the independently justified allowance is $\lVert\mathbf H\rVert\le 0.02\,\mathrm N$ throughout the interval. The permitted acceleration magnitude is at most $0.01\,\mathrm{m/s^2}$. For exact inputs, we can also work backwards from the observed acceleration.

| Observed acceleration magnitude | Haze magnitude required by the account | Verdict |
|---:|---:|---|
| $0.006\,\mathrm{m/s^2}$ | $0.012\,\mathrm N$ | Within the allowance |
| $0.015\,\mathrm{m/s^2}$ | $0.030\,\mathrm N$ | Outside the allowance |

The second observation challenges the joint assumptions. It supplies no identity for a missing interaction. The first observation is just as revealing. It fits the empty account, yet the nonzero acceleration conflicts with freedom in the stipulated inertial frame.

An exercise book often supplies the stronger idealisation $S=\{\mathbf 0\}$. Then a null particle has zero acceleration. The two opposing pulls still show why even that result cannot establish freedom.

## 4. The photon and the work left for Newton I

E6 gives the physical premise of freedom. Other objects do not influence the particle's trajectory. E2 gives the consequence. In an inertial frame a free particle exhibits uniform motion. This applies equally to a free material particle and a free photon.

The difference appears when we try to account for a departure from uniform motion.

- **Material particle.** With $\mathbf C_0=\mathbf 0$, the required haze is $m\mathbf a$. P-FS4 lets us ask whether that vector belongs to $S$.
- **Photon.** E6 permits the free-particle description. The material-object entries supply no inertial mass for a photon, so there is no corresponding $\mathbf H/m$ calculation. We can still ask how the velocity along a given trajectory changes (K12). Substituting $m=0$ into E8 would apply that entry outside its domain.

Thus the contrast in the “wiggle” example is between a **null material particle** and a **free photon**. A free material particle is under the same uniform-motion requirement as a free photon. If a photon departs from uniform motion, these entries give us grounds to revisit the premises and no material haze calculation to explain the departure. They establish no general prohibition on photon deflection.

The April 2026 Newton I correction considered a material particle **already given as free**. Its calculation went from an empty list to zero net force. With P-FS1 installed, that step needs one more fact. If freedom and the inertial frame are given, uniform motion fixes $\mathbf a=\mathbf 0$, and for an empty account Newton II and Force-Sum then require $\mathbf H=\mathbf 0$. If only the empty account is given, the same argument cannot run backwards.

**An empty account can leave the motion open. Freedom in an inertial frame settles it.** This is the precise sense in which Newton I retains a job of its own here. The specific inference that fails is from an empty list to freedom. Formal independence of the laws is a separate question.

## Status and sources

This records Can's distinction and the deductions worked through in the VD Newton discussion of 11 December 2026. “Null particle” and `interaction-count` are working proposals. The record changes no entries. How to justify the admissible haze for a particular observation and interval remains open.

- **VD-Newton @ `54958386d9c47606de144086cb10dfd594e56dfc`.** The [Design 3 dictionary](https://github.com/canvalidk/VD-Newton/blob/54958386d9c47606de144086cb10dfd594e56dfc/09_design_3/newton_design_3.py#L100-L198) supplies K16, E2–E11 and P-FS1–P-FS4. The [entry ledger](https://github.com/canvalidk/VD-Newton/blob/54958386d9c47606de144086cb10dfd594e56dfc/09_design_3/DESIGN_3_ENTRY_STRUCTURE.md) distinguishes the installed entries from the proposed recursion.
- **VD-docs @ `dff7227f5fc61b8a28ba7c2a9c831388beeb549e`.** The [Newton I correction, §§4–5](https://github.com/canvalidk/VD-docs/blob/dff7227f5fc61b8a28ba7c2a9c831388beeb549e/Newton-analysis/vd_design_3_newton_i_correction.md#L55-L72) gives the earlier empty-list and photon arguments. The [September haze discussion, §§10–11](https://github.com/canvalidk/VD-docs/blob/dff7227f5fc61b8a28ba7c2a9c831388beeb549e/Newton-analysis/_dscn_haze/NML3_HAZE_AND_THE_LOGIC_OF_NEWTONIAN_FORCE_ACCOUNTS_2026-09-10.md#L261-L297) separates kinds of zero. The [car example](https://github.com/canvalidk/VD-docs/blob/dff7227f5fc61b8a28ba7c2a9c831388beeb549e/Newton-analysis/_dscn_haze/HAZE_APPROXIMATE_CAR_PREDICTIONS_AND_CORE_NM_2026-09-12.md) distinguishes required from allowed haze. [The language of approximation, §§2 and 4](https://github.com/canvalidk/VD-docs/blob/dff7227f5fc61b8a28ba7c2a9c831388beeb549e/Newton-analysis/_dscn_haze/HAZE_AND_THE_LANGUAGE_OF_APPROXIMATION_2026-09-13.md) separates unnamed influence from named members. The [12 November discussion, §§2–6](https://github.com/canvalidk/VD-docs/blob/dff7227f5fc61b8a28ba7c2a9c831388beeb549e/inbox/how_the_list_works_contribution_recursion_2026-11-12.md#L93-L250) supplies the numbering and stopping rule.

**Handoff at writing.** Staged in VD-Newton under `pass to VD-docs/` for the haze discussion at `Newton-analysis/_dscn_haze/`. Managed intake pending.
