# Consistency Check: Elongation + Flux Continuity + Reciprocal Closure vs Target Shadow
Date: 2026-12-07

## Question
Does the combination of Law 5 (linear elongation R = R0 + λs), flux continuity (g(s) = a(v)(ξ/s)²), and Law 6 (reciprocal closure) force T at a surface/throat to the specific value required for b_c/M = 3.265?

## Result
No. The three statements do not determine a unique map from the cone coordinate s to the metric function T.
- Linear elongation fixes the radial profile R(s).
- Flux continuity fixes the falloff of the carrier g(s) once the source strength a(v) and scale ξ are given.
- Reciprocal closure permits any positive T.

The weak-field relation g ≈ −(1/2) dT/dr recovers the inverse-square shape of g but does not fix the absolute value of T at a finite location without additional boundary conditions or field equations.

## Numerical illustration
For the example throat of notes/one-end-and-observer.md (minimum optical radius 2), the target b_c/M = 3.265 requires T ≈ 0.375. Flux continuity supplies a value of g at that location, but the absolute T remains free. No intersection is forced.

## Status
The target remains reachable under Law 5 + Law 6 alone (as shown in the surface-shadow note), but it is not selected by the locked constraints. The consistency check does not close.
