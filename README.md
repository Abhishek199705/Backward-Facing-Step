# Backward-facing step in OpenFOAM

Turbulent airflow over a backward-facing step, a mesh sensitivity check, and a custom solver for transient temperature and CO2 transport. I took up this project to try modifying solvers and found the one way coupling to be a good starting point.

Software: OpenFOAM Foundation v6 (`simpleFoam`, k-omega SST, finite volume). The scalar solver, `thermalSpeciesTransportFoam`, is the modified solver.
## Airflow and meshes

Steady, incompressible flow with an inlet velocity of 10 m/s. I ran three meshes (base, medium, fine), all generated with `blockMesh`.

To locate the reattachment, I interpolated between neighbouring wall faces where the streamwise wall shear stress changes sign.

| Mesh | WSS zero crossing |
|---|---:|
| Base | 194.470 mm |
| Medium | 201.788 mm |
| Fine | 201.536 mm |

Medium and fine differ by 0.252 mm (0.125% of the fine value). I would not call this mesh independence yet. The crossing was still moving between iterations, and the wall geometry changes close to it. The number is a candidate reattachment indicator and is not validated against experiments.

![Mesh sensitivity](figures/01_WSS_mesh_comparison.png)

## Convergence

On the medium mesh, the crossing drifted slowly in the late iterations and the SIMPLE residual criterion was never met.

![Medium convergence](figures/02_WSS_medium_convergence.png)

The fine mesh met its residual criterion at iteration 3623, but the crossing still moved afterwards. So low residuals did not mean this quantity had converged, and I now check the quantity I actually care about, not just the residuals.

![Fine convergence](figures/03_WSS_fine_convergence.png)

## WSS vs. near-wall velocity

I also compared the WSS zero crossing with the zero crossing of the velocity along a sampling line. The line sits a little above the wall, so the two positions do not have to match.

![WSS and velocity](figures/04_WSS_vs_nearWall_velocity.png)

## Temperature and CO2 transport

`thermalSpeciesTransportFoam` solves transient temperature and CO2 transport on the frozen airflow field from the runs above, so the momentum equations are not solved again at each scalar step. The effective diffusivity is molecular plus turbulent.

Initial conditions: ambient 300 K, a local hot spot at 330 K, and a local CO2 mass fraction of 0.1.

I ran two time steps to 0.5 s: 1e-4 s (baseline) and 5e-5 s (half). In the results I looked at, the differences were small.

## Repository

```text
cases/
  SST-airflow/
  mesh-sensitivity/   base, medium, fine
  thermal-species/    baseline-dt, half-dt
solver/
  thermalSpeciesTransportFoam/
figures/
results/
```



## Limitations
- No experimental validation.
- The scalar runs use a frozen flow field, not fully coupled momentum and scalar transport.
