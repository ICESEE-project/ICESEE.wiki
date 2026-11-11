# ICESEE user and developer guide

ICESEE couples ensemble data assimilation to forward models, including Icepack,
ISSM, Lorenz and flowline examples. Execution support depends on the model
adapter, selected analysis and installed numerical environment.

## Start with your task

| Task | Guide |
|---|---|
| Take over operations while the principal developer is away | [Production handover](12.-Production-handover) |
| Install or reuse an environment | [Installation](1.-Installation) and [HPC deployment paths](13.-HPC-deployment-paths) |
| Trace code or configure a change | [Architecture and configuration](14.-Architecture-and-configuration) |
| Run and configure an example | [Usage](2.-Usage) and [Short tutorials](8.-Short-Tutorials) |
| Reproduce a small Lorenz, Icepack or ISSM exercise | [Sample runs and verification](18.-Sample-runs-and-verification) |
| Update source without rebuilding dependencies | [Source updates and submodules](9.-Source-updates-and-submodules) |
| Understand inversion, parameter updates and supporting developments | [Inversion and current developments](17.-Inversion-and-current-developments) |
| Understand the four computational workflows | [Parallelization modes](15.-Parallelization-modes) |
| Choose MPI ranks, nodes and an execution mode | [Execution modes and HPC](10.-Execution-modes-and-HPC) |
| Run the Idealized PIG example | [PIG walkthrough](11.-Idealized-PIG-workflow) |
| Diagnose a failed or quiet run | [Common issues](6.-Common-Issues-and-solutions) |
| Couple Icepack or ISSM, or onboard a new application | [Model coupling and application onboarding](16.-Model-coupling-and-application-onboarding) |
| Add a model adapter | [Model integration](3.--Guide-to-Integrating-Models-into-the-ICESEE-Framework) |
| Work on the library | [Development notes](5.-Development-Notes) |

## Select the documented code

The November 2026 PIG runtime repairs are published on `features_debug`, verified
at `3748e416d3a8120cc860119bd7224c6f9ad41ff7` on 10 November 2026. This includes the corrected `state-columns-v2` clock and subsequent CI-parity repairs. The parent ICESEE-Spack pin and
older `main` checkouts may select earlier scientific code. Record the source
hash and actual import location; updating one checkout does not update another.
These pages distinguish the tested path from optional or unvalidated features.

The compact ISSM teaching exercises also use the [later runtime corrections](https://github.com/ICESEE-project/ICESEE/pull/74) identified during this handover. Their [sample records](18.-Sample-runs-and-verification) retain the exact corrected source and resource policy; the earlier scientific baseline alone does not include those corrections.

Mode 3 is selected with `--execution_mode=3`; there is no additional PIG opt-in
flag at the verified revision. Native execution requires a registered adapter.
A mode number does not guarantee that every backend supports the same spatial
decomposition, filter, history format or restart topology.

## Other reference material

- [Configuration reference](https://github.com/ICESEE-project/ICESEE/blob/86fa75ea4d13b820bc7703d8669289fc44e37df5/config/README.md)
- [Package build guide](4.-Build-ICESEE-as-a-package)
- [ISSM/MATLAB on macOS](7.-ISSM-Matlab-Installation-Guide-for-macOS)
- [ISSM dual builds](7.1-ISSM-Dual-Build-Setup)
- [ICESEE source and issues](https://github.com/ICESEE-project/ICESEE)
- [ICESEE-Spack source](https://github.com/ICESEE-project/ICESEE-Spack)
- [ICESEE-Containers recipes](https://github.com/ICESEE-project/ICESEE-Containers)
- [Detailed student and developer handbook](https://github.com/ICESEE-project/ICESEE/blob/86fa75ea4d13b820bc7703d8669289fc44e37df5/docs/handbook/README.md)

ICESEE passes a flat runtime context, `icesee_kwargs`, through configuration,
model initialization, forecast, analysis and storage. Execution changes should
preserve the chosen scientific experiment and filtering method. Compare complete
member states and restart behavior as well as plotting ensemble means.

Report problems with source/import provenance, exact commands, YAML, input
identifiers, allocation, process exits, logs and inspected outputs. Exclude
credentials and private datasets. See [Common issues](6.-Common-Issues-and-solutions)
for the reproducibility checklist.

The [technical-report draft](https://github.com/ICESEE-project/ICESEE/blob/86fa75ea4d13b820bc7703d8669289fc44e37df5/paper/production-report/ICESEE-technical-report.pdf) explains execution modes, model coupling, inversion, physical inference and retained verification. The [readiness checklist](https://github.com/ICESEE-project/ICESEE/blob/86fa75ea4d13b820bc7703d8669289fc44e37df5/docs/handbook/production-readiness.md) separates exercised procedures from open project decisions. The earlier handover documentation was published in [PR 73](https://github.com/ICESEE-project/ICESEE/pull/73); the later ISSM runtime corrections are identified separately in [PR 74](https://github.com/ICESEE-project/ICESEE/pull/74) and the exact [sample records](18.-Sample-runs-and-verification).
