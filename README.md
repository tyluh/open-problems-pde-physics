# Open problems in PDE, statistical physics, and transport theory

A collected list of 26 open problems, offered for the [Left to Solve](https://lefttosolve.com/) catalog. Mostly partial differential equations and physics: free-boundary problems, nucleation in supercooled liquids, glass-transition kinetics, transport across membranes, flow in branching networks, and oxygen transport by particles at low Reynolds number.

Each problem is stated to stand on its own. Where a classical or simplified version is already solved, the statement given is the unsolved extension, and the status says so:

- **open** — open as stated.
- **partially open** — a classical or simplified version is solved; the statement here is the open extension.

The same list in structured form (title, statement, fields/tags, status) is in [`problems.json`](problems.json), shaped like the problem objects in the open-math-agents catalog data files, so it can be merged or reformatted as needed.

---

## 1. The supercooled Stefan problem: singularity formation at the front

**Field:** Partial differential equations / free-boundary problems  
**Status:** open

Consider a liquid held below its freezing temperature, described by the heat
equation in the liquid region, with a moving solidification front. On the front,
temperature equals the freezing temperature depressed by surface tension through
the Gibbs–Thomson relation, and the front velocity is proportional to the jump in
heat flux across it. Starting from a smooth, slightly perturbed planar front,
determine whether the front necessarily develops a singularity (a cusp or tip
splitting event) in finite time, and if so, characterize the singularity's
profile and the conditions on undercooling and surface tension that decide
between singularity formation and restabilization.

## 2. Tip selection in dendritic solidification (microscopic solvability)

**Field:** Partial differential equations / pattern formation  
**Status:** partially open

A needle crystal grows into an undercooled melt. Without surface tension, the
governing free-boundary problem admits a continuous family of needle solutions
parameterized by tip velocity; with small anisotropic surface tension, only a
discrete set survives. Prove, for the full three-dimensional problem with
anisotropic surface tension, that the selected tip velocity and radius satisfy a
unique solvability condition in the limit of vanishing surface tension, and
derive the selection law's dependence on anisotropy strength.

## 3. Homogenized equations for a mushy zone with evolving microstructure

**Field:** Partial differential equations / homogenization theory  
**Status:** partially open

A solidifying alloy or solution forms a mushy zone: a porous matrix of solid
dendrites permeated by liquid whose composition differs from the bulk. Starting
from the microscale equations (heat conduction, solute diffusion, Stokes flow in
the pore space, local equilibrium on the dendrite surfaces), derive by
homogenization a closed macroscale system for temperature, mean composition,
and solid fraction, with effective coefficients computed from the pore geometry,
and prove the homogenized system is the rigorous limit of the microscale one as
the dendrite spacing tends to zero.

## 4. Survival probability of a supercooled volume

**Field:** Stochastic processes / statistical physics  
**Status:** open

A volume V of liquid is cooled to a fixed temperature below its freezing point
and held there. Crystallization begins at nucleation events that occur at
random, at a rate per unit volume per unit time J(T) for homogeneous events and
at additional rates attached to suspended particles and container surfaces.
(a) Give the probability that the volume remains entirely liquid after time t.
(b) The practical question is the scaling: at what volume does the survival
probability over a fixed holding time fall below one half, as a function of J(T)
and the surface terms? (c) Open part: J(T) predicted by classical nucleation
theory disagrees with measured rates by many orders of magnitude for most
liquids. Determine the correction to the classical rate that follows from a
non-spherical, diffuse-interface nucleus, and state whether it closes the gap
for water.

## 5. Predicting the critical warming rate of a glass-forming solution

**Field:** Statistical physics / kinetics of phase transitions  
**Status:** open

A glass-forming aqueous solution is cooled fast enough to avoid crystallization
and reaches a glass. On rewarming at rate R, crystallization begins at a
temperature that depends on R, because nuclei formed during cooling grow, and
new nuclei form, in the temperature window where growth is fast. Given the
nucleation rate J(T) and crystal growth rate U(T) as functions of temperature,
derive the minimum warming rate R_c that keeps the crystallized volume fraction
below a chosen tolerance (the time–temperature–transformation construction made
rigorous), and determine how R_c scales with the separation between the
temperature of maximum nucleation and the temperature of maximum growth. No
closed-form or rigorously bounded expression for R_c in terms of J and U
currently exists; the quantity is measured case by case.

## 6. Crystallization kinetics of a glass during long storage below the glass transition

**Field:** Statistical physics / materials physics  
**Status:** partially open

A glass is stored at a temperature below its glass transition temperature Tg for
a very long time. Two slow processes run: structural relaxation of the glass
toward the equilibrium liquid line (physical aging), and nucleation at rates
that are small but nonzero. Determine the time to a fixed small crystallized
fraction as a function of storage temperature offset below Tg, using a
relaxation model (for example a stretched-exponential enthalpy recovery law)
coupled to nucleation kinetics, and determine whether there is a storage
temperature that maximizes the time — trading slower relaxation against the
nucleation rate's own temperature dependence.

## 7. The Kauzmann bound for aqueous glass formers

**Field:** Statistical physics  
**Status:** partially open

For a supercooled liquid, extrapolating the entropy difference between liquid
and crystal below the melting point reaches zero at the Kauzmann temperature
T_K. Determine, for a model aqueous solution with a realistic excess-entropy
curve, whether the glass transition intervenes before T_K for all achievable
cooling protocols, and compute the configurational entropy at Tg as a fraction
of the entropy of fusion. State the result as a bound on how far below Tg any
storage protocol can usefully go.

## 8. The two-factor cooling problem, stated quantitatively

**Field:** Ordinary differential equations / mathematical biology (transport phenomena)  
**Status:** partially open

phenomena).

A membrane-bounded aqueous compartment containing a dissolved solute is cooled
at constant rate B. Water crosses the membrane at a rate set by the hydraulic
conductivity L_p(T), which falls with temperature by an Arrhenius law; solute
crosses more slowly, characterized by a permeability and a reflection
coefficient (the Kedem–Katchalsky two-parameter description), and the
compartment's equilibrium volume follows the Boyle–van 't Hoff relation. Cooling
concentrates the remaining liquid, which depresses its freezing point; the
probability per unit time of ice forming inside the compartment rises steeply
with the amount of supercooling of the interior. Two damage integrals compete:
one accumulating with time spent in concentrated solution at high subzero
temperatures (dominant at small B), one given by the probability of internal ice
(dominant at large B). Prove that the total damage, as a function of B, has a
unique interior minimum under stated conditions on L_p(T) and the nucleation
rate, and derive how the minimizing B scales with compartment size, membrane
conductivity, and its activation energy.

## 9. Optimal addition and removal of a permeating solute under volume constraints

**Field:** Optimal control theory  
**Status:** open

A membrane-bounded compartment (water and solute transport as in Problem 8) is
exposed to an external concentration c_ext(t) that the experimenter controls.
The compartment's volume must stay within a prescribed band [V_min, V_max] at
all times, and a toxicity cost accumulates as a functional of internal
concentration and time. Find the control c_ext(t) that moves the compartment
from zero internal solute to a target internal concentration, and later back to
zero, in minimum total cost, subject to the volume constraint — and prove
whether the optimal control is bang-bang, a ramp, or a sequence of steps, as a
function of the membrane parameters.

## 10. Recrystallization kinetics in a concentrated frozen solution

**Field:** Statistical physics / coarsening theory  
**Status:** partially open

A frozen aqueous solution holds a population of ice crystals in a concentrated
liquid matrix. At fixed subzero temperature, large crystals grow at the expense
of small ones (Ostwald ripening), driven by the curvature dependence of the
melting point. The classical Lifshitz–Slyozov–Wagner theory assumes a dilute
dispersion and diffusion-limited growth in an infinite medium. Extend the
theory to the concentrated case — crystal volume fractions of order one half,
finite matrix channels between crystals, and solute rejection at the moving
interfaces — and determine the growth law for the mean crystal radius and the
shape of the asymptotic size distribution.

## 11. Thermal stress and fracture of a glass-forming body under a prescribed cooling history

**Field:** Continuum mechanics / fracture mechanics  
**Status:** partially open

A body of glass-forming liquid is cooled through its glass transition at a
prescribed rate, possibly different at the surface and the interior. Below the
transition the material is an elastic solid with a thermal expansion
coefficient that differs from the liquid's; near the transition it is
viscoelastic and stress relaxes on a temperature-dependent timescale. Compute
the residual stress field after cooling to a uniform low temperature, and
derive a fracture criterion: the largest body size, or the fastest cooling
rate, for which the maximum principal stress stays below the material's
fracture strength everywhere. The criterion is known in closed form only for
slabs and spheres under uniform cooling; the open problem is the criterion for
arbitrary geometry and for cooling histories with a spatially nonuniform rate.

## 12. Volumetric heating: uniformity limits of internal heat generation

**Field:** Partial differential equations / electromagnetic theory  
**Status:** open

A cold solid body of characteristic size L must be warmed through a temperature
window as fast as possible, because a competing process (Problem 5) runs inside
the window. Heat supplied at the surface diffuses inward on the timescale
L²/κ, which grows with size; heat generated volumetrically — by an applied
electromagnetic field absorbed throughout the body, or by dispersed magnetic
particles driven by an alternating field — does not have that scaling, but its
deposition profile is nonuniform and temperature-dependent. For a sphere with
temperature-dependent absorption, determine the deposition profile that
minimizes the maximum temperature difference across the body during a warm at
prescribed mean rate, and find the largest L for which the spread can be kept
below a given tolerance.

## 13. The bioheat equation with a phase-change sink and a moving perfusion field

**Field:** Partial differential equations  
**Status:** open

A region of porous, fluid-perfused material is described by a Pennes-type
equation: heat conduction, a perfusion source term proportional to the
difference between local temperature and the temperature of the perfusing
fluid, and advection by the perfusing flow. Now let the material undergo a
phase change in part of the region, so the perfusion field itself changes —
channels blocked by solid phase carry no flow. Formulate the coupled system
(temperature, phase boundary, perfusion field with phase-dependent
permeability), prove existence of weak solutions, and determine whether the
phase boundary can advance into a region the perfusion can no longer reach —
a self-sealing front.

## 14. Optimal branching: Murray's law beyond steady laminar flow

**Field:** Calculus of variations / fluid mechanics  
**Status:** partially open

A channel network distributes fluid from one inlet to a volume of outlets.
Minimizing the sum of pumping power and a cost proportional to channel volume
gives the classical branching law: the cube of a parent channel's radius equals
the sum of the cubes of its children's radii. Extend the optimization to
(a) pulsatile flow, (b) a shear-thinning (non-Newtonian) fluid, and (c) a
network whose channels can be partially obstructed, so the design objective is
expected delivered flow under random obstruction rather than nominal flow.
Determine in each case whether a power-law branching rule survives, and with
what exponent.

## 15. Washout kinetics and the inverse problem of compartment distributions

**Field:** Inverse problems / analysis  
**Status:** open

A network of compartments with a distribution of transit times is perfused with
a tracer, or with a solution whose concentration ramps in time; the outlet
concentration is observed. The outlet curve is the Laplace transform of the
transit-time distribution. Recovering that distribution is an ill-posed inverse
Laplace problem. Determine the best achievable resolution: given outlet data
with noise level δ, how many independent features of the transit-time
distribution (modes, quantiles, tail mass) can be recovered with controlled
error, and which regularization achieves it? Apply the bound to the concrete
question of detecting a subpopulation of compartments whose transit time is ten
times the median — the signature of a region the perfusate barely reaches.

## 16. Minimum-cost delivery of a solute through a network under a toxicity budget

**Field:** Optimal control theory / network flows  
**Status:** partially open

A branching network (geometry as in Problem 14) is perfused with a solution
whose inlet concentration c_in(t) is controlled. Every point of the surrounding
medium must reach at least a target concentration of the solute by time T —
that is the delivery requirement — while a cost accumulates everywhere as a
functional of local concentration and exposure time (the solute is damaging in
proportion to dose). Find the inlet protocol c_in(t), and the flow rate
protocol if it too is controlled, that meets the delivery requirement at
minimum total cost, and determine how the minimum cost scales with network
depth and with the spread of transit times from Problem 15.

## 17. Oxygen delivery by discrete carriers: the stochastic Krogh problem

**Field:** Stochastic processes / transport theory  
**Status:** open

The classical result (1919, solved) gives the oxygen concentration field around
a single straight channel supplying a surrounding cylinder of consuming
material by diffusion, with the channel treated as a continuous source at fixed
concentration. Replace the continuous source with reality at small scales: the
channel carries discrete particles, each storing a finite quantity of oxygen
and releasing it at a rate depending on local concentration, arriving as a
point process in time. Determine the distribution — not just the mean — of the
minimum oxygen concentration in the cylinder, and the probability that any
point falls below a critical concentration, as a function of particle size,
particle spacing, and consumption rate.

## 18. Storage capacity of a pressurized microsphere versus diffusive release

**Field:** Mathematical physics / transport theory  
**Status:** partially open

A rigid spherical shell of radius a and wall thickness h stores gas at internal
pressure P (of order 1,000 atmospheres in the design on record) and releases it
through the wall, or through controlled pores, at a rate driven by the
concentration difference across the wall. Given a fracture-strength bound on
the wall material, derive the maximum storable gas per unit particle volume as
a function of a, and the release timescale as a function of wall permeability.
Then the transport question: a suspension of such particles at volume fraction
φ in a flowing liquid delivers gas to a consuming region; determine the
effective delivery capacity per unit volume of suspension relative to the same
volume of a dissolved-gas carrier at physiological partial pressures, and find
the particle radius that maximizes delivered gas per unit added suspension
viscosity.

## 19. Dissolution kinetics of a gas-filled microbubble in a flowing liquid

**Field:** Partial differential equations / fluid mechanics  
**Status:** partially open

A spherical gas bubble of initial radius a₀, stabilized by a thin shell, is
injected into a flowing liquid undersaturated in the bubble's gas. The bubble
shrinks as gas dissolves across its surface (the Epstein–Plesset mechanism),
while the flow renews the surrounding liquid and the shell's permeability may
change as it dissolves. Compute the bubble's lifetime and the spatial profile
of released gas along the flow path, and determine the initial size
distribution that maximizes the fraction of the gas released inside a target
region rather than upstream of it.

## 20. Collective transport of a dense suspension at low Reynolds number

**Field:** Fluid mechanics / statistical physics  
**Status:** partially open

Particles of radius a move in a viscous liquid at Reynolds number ≪ 1, at
volume fractions φ up to 0.5 — far beyond the dilute regime where Stokes' law
for an isolated sphere and the Einstein viscosity correction hold. Determine
the effective viscosity and the shear-induced self-diffusivity of the
suspension as functions of φ in the dense regime, and in particular whether a
suspension of particles that actively load and unload a dissolved gas (changing
their effective buoyancy and the liquid's composition as they go) develops
macroscopic concentration patterns — a collective instability — absent for
passive particles.

## 21. Size scaling of cooling and warming: why small is easy

**Field:** Mathematical physics / scaling analysis  
**Status:** partially open

For a body of characteristic size L cooled or warmed at its surface, the
internal temperature spread scales as L²/κ times the surface rate, while the
rate limits set by phase-change kinetics (Problems 4 and 5) are
size-independent properties of the material. Derive the critical size L* at
which surface-driven protocols necessarily violate a prescribed internal
temperature-spread tolerance during warming through a fixed temperature window,
and show how L* moves when volumetric heating (Problem 12) replaces surface
heating. State the result as a bound: the largest body, in grams for an
aqueous system, that a given protocol class can carry through the window.

## 22. Damage as a functional of a temperature history: the exposure-integral problem

**Field:** Analysis / survival theory  
**Status:** partially open

A sample accumulates damage during a process at an instantaneous rate k(T, c)
depending on temperature and on the local concentration of a protective solute,
both varying in space and time. The total damage is the integral of k over the
process. (a) Given only a recorded temperature history at the surface and a
known concentration protocol, bound the total damage from above and below.
(b) Determine which single scalar summary of the temperature history — time
above a threshold, an Arrhenius-weighted integral, a two-parameter family —
best predicts measured damage across a library of cases, in the sense of
maximal explained variance, and prove the sense in which the Arrhenius-weighted
integral is the right summary when k has Arrhenius form. (c) Open part: the
existing exposure measures in use count time and temperature but omit the
protective solute's concentration and the medications present; derive the
correction terms.

## 23. Distinguishing loss from under-recovery in a counting measurement

**Field:** Statistics  
**Status:** open

A measurement pipeline counts molecular species in a sample and reports
relative abundances. After a treatment, one class of species is systematically
under-represented. Two explanations fit the same data: the treatment removed
or degraded that class, or the treatment changed the sample so the pipeline
recovers that class less efficiently. Without spike-in standards (known
quantities of exogenous material added before processing), are the two
explanations identifiable from the count data alone? If not — the expected
answer — characterize exactly which additional measurement (spike-ins at which
stage, an orthogonal counting method on a subsample) restores identifiability,
and give the minimum spike-in design that separates the two explanations at a
stated confidence level.

## 24. Metabolic suppression and the temperature-scaling of waiting time

**Field:** Mathematical biology / dynamical systems  
**Status:** open

A chemical reaction network's rates scale with temperature by individual
Arrhenius factors with different activation energies, so cooling does not slow
all processes uniformly: the network's slow modes change identity as
temperature falls. For a network with a damage mode (a reaction sequence whose
progress is irreversible) and a maintenance mode (one that repairs or holds
state), determine the temperature that maximizes the ratio of maintenance rate
to damage rate, and the total waiting time purchasable by holding at that
temperature versus at a lower one. Determine whether an interior optimum
exists generically, or only for special activation-energy orderings.

## 25. Thermal hysteresis by adsorption–inhibition: the curved-interface bound

**Field:** Statistical physics / interfacial phenomena  
**Status:** partially open

Certain proteins adsorb to the surface of a growing ice crystal and pin the
interface between adsorption sites spaced d apart. The interface can then
advance only by bulging between the pins, and the curvature raises the local
freezing-point depression through the Gibbs–Thomson effect, halting growth
until the undercooling exceeds a threshold — the measured thermal hysteresis.
Derive the threshold undercooling as a function of d and the interfacial
energy, for a three-dimensional interface bulging between a disordered array of
pins (existing derivations assume a regular lattice), and determine the
spacing distribution that maximizes hysteresis at fixed surface coverage.

## 26. Controlled extracellular freezing: the coupled ice–solute–volume system

**Field:** Ordinary differential equations / transport phenomena  
**Status:** partially open

A population of membrane-bounded compartments sits in an extracellular medium
in which ice has formed, so the medium's solute concentration is set by the
ice fraction through the phase diagram, rising as temperature falls. Each
compartment loses water to the medium (Problem 8's transport law) and so
concentrates internally and avoids internal ice, at the price of shrinkage and
solute exposure. For a prescribed cooling schedule, compute the trajectory of
the coupled system (ice fraction, medium concentration, compartment volume
distribution), and find the cooling schedule that keeps every compartment's
volume above a survival threshold while keeping internal supercooling below
the nucleation threshold of Problem 4. Determine how the answer changes when
the compartments can synthesize and export an additional solute of their own
on a slow timescale.
