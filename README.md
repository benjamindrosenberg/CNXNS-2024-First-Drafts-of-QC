# First Drafts of Quantum Computing: What Is A Qubit? Where is the Qubit??

> **Exhibited at CNXNS (2024)**
> University of Detroit Mercy — a formal campus event exploring
> the relationship between art and science.
>
> **Collaborators:** Benjamin Rosenberg, Turner Woodward, Dawn Archey
>
> **Implementation:** [qubit_earth](https://github.com/alex-woodward/qubit_earth)
> (Turner Woodward) — Cesium Ion / JavaScript

---

## Overview

*First Drafts of Quantum Computing* is an interactive web-based
animation developed using the JavaScript-based Cesium Ion SDK,
exhibited as part of CNXNS 2024, a University of Detroit Mercy
event centered on the fundamental relationship between art and
science.

The installation uses the Bloch sphere — one of the primary
visualization tools for quantum behavior — as its central object.
In quantum computing, the Bloch sphere encodes the state of a
qubit: by convention, an arrow from the sphere's center pointing
to the north pole represents the classical |0⟩ state; pointing
to the south pole represents |1⟩. The space between these poles
encodes superposition — the genuinely quantum condition in which
a qubit is neither 0 nor 1 but a weighted combination of both.

The installation is designed for a general audience with no prior
physics background. Rather than introducing the Bloch sphere
through its mathematical formalism, it proceeds from a prior
question: *how does our everyday intuition about location and
orientation inform — or fail to inform — our intuition about
quantum physical phenomena?*

---

## The Central Questions

The installation poses three questions for visitors to explore:

**"How does our intuition about our place in the world inform
our intuition about quantum physical phenomena?"**

We navigate the physical world using three spatial axes. The
Bloch sphere also recognizes three axes of rotation. Is our
everyday notion of location rich enough to support quantum
intuition — or does it require extension?

**"What about quantum spin — what does it mean to undergo a
complete rotation?"**

Classical objects return to their original state after a 360°
rotation. A quantum spin-1/2 particle does not — it requires
a 720° rotation to return to its original state. This
counterintuitive property, which has no classical analogue,
is one of the phenomena the installation is designed to make
viscerally accessible.

**"Where should we start?"**

The installation takes the visitor's own spatial orientation
as the starting point — grounding an abstract quantum concept
in the most immediate physical intuition available.

---

## The Bloch Sphere

The Bloch sphere is a unit sphere in which every point on the
surface represents a valid pure quantum state of a two-level
system (qubit). Its axes correspond to the expectation values
of the Pauli spin operators:

```
Z-axis: |0⟩ (north pole) and |1⟩ (south pole)
X-axis: |+⟩ = (|0⟩ + |1⟩) / √2 and |−⟩ = (|0⟩ − |1⟩) / √2
Y-axis: |i⟩ = (|0⟩ + i|1⟩) / √2 and |−i⟩ = (|0⟩ − i|1⟩) / √2
```

A general qubit state is written:

```
|ψ⟩ = cos(θ/2)|0⟩ + e^(iφ) sin(θ/2)|1⟩
```

where θ is the polar angle and φ is the azimuthal angle on
the sphere. Measurement collapses the state to |0⟩ or |1⟩
with probabilities cos²(θ/2) and sin²(θ/2) respectively.

---

## Implementation

The visualization was implemented using the
[Cesium Ion SDK](https://cesium.com/platform/cesium-ion/),
a JavaScript-based platform for 3D geospatial visualization.
Cesium Ion was chosen for its ability to render interactive
3D objects in a web browser without requiring specialized
hardware or software installation — making the installation
accessible to a general campus audience.

The Cesium Ion component was co-developed by Benjamin Rosenberg
and Turner Woodward, with mathematical and conceptual guidance
from Prof. Dawn Archey (Mathematics, University of Detroit Mercy).

The canonical implementation is maintained at
[alex-woodward/qubit_earth](https://github.com/alex-woodward/qubit_earth).

---

## Context

This project grew out of a directed study with Prof. Dawn Archey,
who has been mathematics faculty at the University of Detroit Mercy
since 2011. The installation was developed for and exhibited at
CNXNS 2024, a University of Detroit Mercy event whose theme was
the fundamental relationship between art and science.

---

## Repository Structure
```
/
+-- README.md
+-- CNXNS_artist_statement.pdf
```
