# Fork B: Surface Shadow under Law 5 + Law 6
Date: 2026-12-07

## Setup
No vacuum Einstein equations assumed. Reciprocal closure only: g_tt = -T, g_rr = T^{-1}.
A surface at coordinate radius r_s stops light. The critical impact parameter for a ray that grazes the surface is
\[ b_c = r_s / \sqrt{T(r_s)}. \]
Target: b_c / M = 3.265.

## Required T
\[ T(r_s) = (r_s / M / 3.265)^2. \]
Examples:
- r_s/M = 2.1 → T ≈ 0.414
- r_s/M = 2.5 → T ≈ 0.586
- r_s/M = 3.0 → T ≈ 0.844
- r_s/M = 4.0 → T ≈ 1.501

All of these values of T are allowed by reciprocal closure alone.

## Hourglass check
From notes/one-end-and-observer.md the optical throat has minimum radius 2 (in the example units). With T=1 this yields b_c=2. To reach 3.265 at the same optical radius requires T≈0.375, which is again permitted by the closure.

## Status
Under pure Law 5 + Law 6 (surface shadow, no photon-sphere or vacuum-field assumption) the target b_c/M = 3.265 is reachable for suitable choices of r_s and T(r_s). Whether any such profile is consistent with the linear elongation R = R0 + λs and with the inverse-square carrier from flux continuity is not fixed by the two laws and remains open.
