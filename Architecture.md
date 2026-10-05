# Architecture

This page describes the internal architecture of the CFD library.

## Project Structure

```
cfd/
├── lib/
│   ├── include/cfd/              # Public header files
│   │   ├── api/
│   │   │   └── simulation_api.h        # High-level simulation API
│   │   ├── core/
│   │   │   ├── grid.h                  # Grid data structures
│   │   │   ├── cfd_status.h            # Status/error codes
│   │   │   ├── cfd_init.h              # Library init/finalize
│   │   │   ├── cfd_version.h           # Version constants
│   │   │   ├── derived_fields.h        # Computed field quantities
│   │   │   ├── field_ops.h             # Field operations (velocity magnitude)
│   │   │   ├── indexing.h              # IDX_2D / IDX_3D index macros
│   │   │   ├── logging.h               # Logging utilities
│   │   │   ├── math_utils.h            # min/max/sign helpers
│   │   │   ├── cpu_features.h          # Runtime CPU feature detection
│   │   │   ├── filesystem.h            # Filesystem helpers
│   │   │   ├── gpu_device.h            # GPU device query
│   │   │   └── memory.h                # Memory allocation helpers
│   │   ├── math/
│   │   │   └── stencils.h              # Finite-difference stencils (central, upwind)
│   │   ├── solvers/
│   │   │   ├── navier_stokes_solver.h  # NS solver interface and types
│   │   │   ├── poisson_solver.h        # Poisson solver interface
│   │   │   ├── energy_solver.h         # Energy equation (temperature, buoyancy)
│   │   │   └── turbulence_solver.h     # RANS turbulence model entry points
│   │   ├── boundary/
│   │   │   ├── boundary_conditions.h   # Boundary condition API
│   │   │   └── boundary_conditions_gpu.cuh
│   │   ├── io/
│   │   │   ├── vtk_output.h            # VTK file generation
│   │   │   ├── csv_output.h            # CSV file generation
│   │   │   ├── output_registry.h       # Output registration API
│   │   │   └── checkpoint.h            # .cfdchk save/restore
│   │   └── nn/
│   │       └── cfdnn.h                 # .cfdnn neural-network inference
│   └── src/
│       ├── api/                  # API implementations
│       │   ├── simulation_api.c
│       │   ├── solver_registry.c
│       │   └── output_registry.c
│       ├── core/                 # Core functionality
│       │   ├── grid.c
│       │   ├── derived_fields.c
│       │   ├── field_ops.c
│       │   ├── filesystem.c
│       │   └── ...
│       ├── io/                   # Input/Output
│       │   ├── vtk_output.c
│       │   ├── csv_output.c
│       │   └── checkpoint.c
│       ├── nn/                   # .cfdnn inference
│       │   ├── cfdnn.c           # Model loading and prediction API
│       │   ├── cfdnn_format.c    # Binary format reader/writer
│       │   ├── cpu/              # Scalar kernels
│       │   ├── avx2/
│       │   ├── neon/
│       │   ├── omp/
│       │   └── simd/             # SIMD dispatch
│       ├── boundary/             # Boundary conditions
│       │   ├── boundary_conditions.c   # Dispatcher (technology-agnostic)
│       │   ├── cpu/
│       │   ├── avx2/
│       │   ├── neon/
│       │   ├── simd/
│       │   ├── omp/
│       │   └── gpu/
│       └── solvers/              # Solver implementations
│           ├── navier_stokes/
│           │   ├── cpu/
│           │   ├── avx2/
│           │   ├── omp/
│           │   ├── simd/
│           │   └── momentum_rhs/
│           ├── linear/           # Poisson/linear solvers
│           │   ├── cpu/
│           │   ├── avx2/
│           │   ├── neon/
│           │   ├── omp/
│           │   ├── gpu/
│           │   └── simd/
│           ├── energy/           # Temperature advection-diffusion
│           │   ├── cpu/
│           │   ├── avx2/
│           │   └── omp/
│           ├── turbulence/       # k-epsilon, Spalart-Allmaras, wall functions
│           │   ├── cpu/
│           │   ├── avx2/
│           │   └── omp/
│           └── gpu/              # CUDA Navier-Stokes solvers (and the no-CUDA stub)
├── examples/                 # 24 example programs
├── tools/
│   └── cfdnn/                # Python .cfdnn model exporter
└── tests/                    # Unit tests
    ├── core/
    ├── math/
    ├── validation/
    ├── solvers/
    ├── simulation/
    ├── nn/
    └── io/
```

## Component Overview

### Simulation API Layer

The `simulation_api.h` provides the high-level interface:

```
simulation_data
├── grid*                  # Computational mesh (2D or 3D)
├── flow_field*            # Solution variables (u, v, w, p, rho, T, turbulence fields)
├── ns_solver_params_t     # Configuration (dt, CFL, viscosity, etc.)
├── ns_solver_t*           # Active solver instance
├── ns_solver_registry_t*  # Solver registry
├── ns_solver_stats_t      # Statistics from last step
├── output_registry*       # Registered outputs
├── run_prefix             # Output directory prefix
├── output_base_dir        # Base output directory (default "../../artifacts")
└── current_time           # Accumulated simulation time
```

### Grid System

The `grid` structure holds the mesh for both 2D and 3D (`grid_create()` allocates it, `grid_initialize_uniform()` or `grid_initialize_stretched()` fills it):

```c
typedef struct {
    double* x;    // x-coordinates of grid points [nx]
    double* y;    // y-coordinates of grid points [ny]
    double* dx;   // x-direction cell sizes [nx-1]
    double* dy;   // y-direction cell sizes [ny-1]
    size_t nx, ny;
    double xmin, xmax, ymin, ymax;

    // 3D extension (nz=1 reproduces 2D behavior)
    double* z;        // z-coordinates [nz] (NULL when nz==1)
    double* dz;       // z-direction cell sizes [nz-1] (NULL when nz==1)
    size_t nz;        // number of points in z-direction (1 for 2D)
    double zmin, zmax;
    size_t stride_z;  // nx*ny when nz>1, 0 when nz==1
    double inv_dz2;   // 1/(dz*dz) when nz>1, 0.0 when nz==1
    size_t k_start;   // 1 when nz>1, 0 when nz==1
    size_t k_end;     // nz-1 when nz>1, 1 when nz==1
} grid;
```

### Flow Field

Solution variables are stored in `flow_field`:

```c
typedef struct {
    double* u;      // x-velocity
    double* v;      // y-velocity
    double* w;      // z-velocity (allocated but zero for 2D)
    double* p;      // pressure
    double* rho;    // density
    double* T;      // temperature
    double* turb_k;         // turbulent kinetic energy (zero when turbulence is off)
    double* turb_eps;       // dissipation rate epsilon
    double* turb_nu_tilde;  // Spalart-Allmaras working variable
    double* nu_t;           // turbulent (eddy) viscosity
    size_t nx, ny, nz;  // Dimensions (nz=1 for 2D)
} flow_field;
```

### Solver Interface

The solver system uses a vtable (function-pointer) architecture:

```
ns_solver_t
├── name, description, version
├── capabilities (bitflags)
├── backend (SCALAR / SIMD / OMP / CUDA)
├── context (opaque solver state)
└── Function pointers:
    ├── init()
    ├── destroy()
    ├── step()
    ├── solve()
    ├── apply_boundary()
    ├── compute_dt()
    └── get_name(), get_description(), get_capabilities()   # optional metadata
```

### Output Registry

The output system uses a registry pattern:

```
output_registry          # opaque; defined in api/output_registry.c
└── entries[]
    ├── field_type (output_field_type enum)
    ├── interval   (steps between outputs)
    └── prefix     (filename prefix)
```

## Key Patterns

### Factory Pattern (Solver Creation)

Solvers are created through a named registry:

```c
// Registration (done internally by the library)
ns_solver_registry_t* registry = cfd_registry_create();
cfd_registry_register_defaults(registry);

// Create a solver instance by name
ns_solver_t* solver = cfd_solver_create(registry, "explicit_euler");
```

`cfd_registry_register_defaults()` registers the `*_gpu` names only in a CUDA build and the `*_omp` names only when OpenMP is found; the `*_optimized` names are always registered, and their `init` returns `CFD_ERROR_UNSUPPORTED` without AVX2. A backend that is unavailable is an error, never a silent fallback to another backend.

### Strategy Pattern (Solver Selection)

All solvers implement the same interface via function pointers:

```c
solver_init(solver, grid, params);
solver_step(solver, field, grid, params, stats);
solver_destroy(solver);
```

### Registry Pattern (Output System)

Outputs are registered once and processed automatically:

```c
simulation_register_output(sim, OUTPUT_VELOCITY, 10, "vel");
simulation_register_output(sim, OUTPUT_CSV_TIMESERIES, 1, "ts");

// Writes all registered outputs at their intervals
simulation_write_outputs(sim, step);
```

## Data Flow

```
User Code
    │
    ▼
Simulation API (simulation_api.c)
    │
    ├──► Output Registry (output_registry.c)
    │        │
    │        ├──► VTK Output (vtk_output.c)
    │        └──► CSV Output (csv_output.c)
    │
    └──► Solver Registry (solver_registry.c)
             │
             └──► Solver Implementations
                  ├── CPU      (navier_stokes/cpu/)
                  ├── AVX2     (navier_stokes/avx2/)
                  ├── OpenMP   (navier_stokes/omp/)
                  └── GPU      (solvers/gpu/)
```

## Memory Layout

Arrays use row-major ordering with a flat index:

**2D indexing:**

```
index = j * nx + i    (IDX_2D macro)

Where:
  i = column index (0 to nx-1)
  j = row index    (0 to ny-1)
```

**3D indexing:**

```
index = k * stride_z + j * nx + i    (IDX_3D macro)

Where:
  stride_z = nx * ny
  i = x-index (0 to nx-1)
  j = y-index (0 to ny-1)
  k = z-index (0 to nz-1)
```

## Solver Implementations

Sixteen solver names are defined (four algorithms by four backends; see the [Solver Guide](Solver-Guide)). Each algorithm is available in multiple backends.

### Explicit Euler

Basic forward-Euler time stepping:
1. Compute convective fluxes
2. Add diffusive terms
3. Apply source terms
4. Update solution: u^(n+1) = u^n + dt * RHS

### Projection Method (Chorin's Algorithm)

Fractional-step method for incompressible flow:
1. Compute intermediate velocity (without pressure)
2. Solve pressure Poisson equation (CG by default; geometric multigrid or multigrid-preconditioned CG via `params.pressure_solver` on `projection` and `projection_omp`)
3. Project velocity to divergence-free field

Each backend builds its pressure solver on its own Poisson backend (scalar, SIMD, OpenMP, or a device-side CG for `projection_gpu`); it never falls back to another one.

### RK2 (Heun's Method)

Second-order Runge-Kutta time integration:
1. Stage 1: forward-Euler predictor
2. Stage 2: evaluate RHS at predicted state
3. Combine with equal weights for O(dt^2) accuracy

Uses periodic stencil indexing in RHS evaluation; BCs applied only after the full step.

### RK4 (Classical Runge-Kutta)

Fourth-order Runge-Kutta time integration with four stages (`k1` to `k4`) and the update `dt/6 * (k1 + 2*k2 + 2*k3 + k4)`. It shares the RHS kernel and the periodic-stencil, BCs-after-the-step rules of RK2, for O(dt^4) temporal accuracy.

### Linear (Poisson) Solvers

The pressure solve uses a `poisson_solver_t` from `solvers/linear/`. Methods: Jacobi, Gauss-Seidel, SOR, Red-Black SOR, CG/PCG, BiCGSTAB, GMRES(m) and geometric multigrid (V/W/F cycles; scalar and OpenMP backends, 2^k+1 grid dimensions). Backends are scalar (`cpu/`), `avx2/`, `neon/`, `omp/` and `gpu/`, selected through a dispatcher in `linear_solver.c`. Parameters are grouped by method (`params.sor`, `params.krylov`, `params.multigrid`); a group the resolved method does not read is refused. GMRES and multigrid each share one algorithm template across backends, which differ only in their vector primitives.

### Energy Equation

`solvers/energy/` advances temperature (advection and diffusion) once per step after the velocity update, and adds Boussinesq buoyancy to the momentum equation. It is enabled by `params.alpha > 0` and has scalar, AVX2 and OpenMP implementations, plus GPU support in the CUDA projection solver.

### RANS Turbulence

`solvers/turbulence/` implements the standard k-epsilon and Spalart-Allmaras models on 2D uniform grids, selected by `params.turb_model`. The eddy viscosity `nu_t` enters the momentum equation as an effective viscosity. Transport uses first-order upwind advection with semi-implicit source terms to keep k, epsilon and nu_tilde positive. Wall functions (log law or Spalding law) apply on `BC_TYPE_NOSLIP` faces of `params.turb_bc`. There are scalar, AVX2 and OpenMP kernels with the same numerics; GPU solvers return `CFD_ERROR_UNSUPPORTED`.

### Convection and Viscous Schemes

`params.convection_scheme` switches the convective terms between central differences and first-order upwind (`stencil_upwind_deriv_*()` in `math/stencils.h`). `params.viscous_scheme` advances the viscous term explicitly or implicitly (backward Euler, Crank-Nicolson); the implicit schemes solve a shifted Poisson problem per velocity component and exist only on `projection` and `projection_omp`.

### SIMD Optimized Backends

AVX2 intrinsics process 4 doubles simultaneously using 256-bit registers. Scalar tail loop handles remainder elements. The `*_optimized` Navier-Stokes solvers are AVX2 only (no NEON kernels) and need `-DCFD_ENABLE_AVX2=ON` plus a CPU with AVX2 and FMA; otherwise `init` returns `CFD_ERROR_UNSUPPORTED`. The linear solvers, boundary conditions and `.cfdnn` inference also have NEON kernels, and the linear-solver SIMD kernels share one template (`simd_template/`) that the AVX2 and NEON files instantiate with architecture-specific macros.

### GPU Solvers

CUDA implementations in `solvers/gpu/` (explicit Euler, projection, RK2, RK4). The solver names are registered only in a CUDA build (`-DCFD_ENABLE_CUDA=ON`); without CUDA a stub provides the GPU query functions and reports the GPU as unavailable. The projection solver runs its CG pressure solve on the device. GPU solvers reject turbulence models, upwind convection and implicit viscous stepping with `CFD_ERROR_UNSUPPORTED`.

### Checkpoint/Restart

`io/checkpoint.c` writes and reads `.cfdchk` files: grid, flow field (including the turbulence state), solver parameters, accumulated time and the solver's registry name, in a versioned little-endian format with a CRC32 trailer. Callbacks and other caller-owned pointers are not stored, and solver scratch buffers are rebuilt when the solver is recreated by name. The simulation API wraps it as `save_simulation_checkpoint()`, `load_simulation_from_checkpoint()` and `restore_simulation_checkpoint()`.

### Neural-Network Inference (`.cfdnn`)

`nn/` is a dependency-free evaluator for small multilayer perceptrons stored in the `.cfdnn` format. Only Dense layers are supported, with fused identity, ReLU, leaky ReLU, tanh, sigmoid or softplus activations. A model is immutable and shareable across threads; an execution context owns the scratch memory and is per-thread. Backends are scalar, SIMD (AVX2 or NEON), and OpenMP over the batch; `CFD_NN_BACKEND_AUTO` picks the best available at context creation, and an unavailable explicit request returns `CFD_ERROR_UNSUPPORTED`. The library does not train models: `tools/cfdnn/` holds a Python exporter. The motivating use is an optional learned eddy-viscosity correction (`params.turb_closure`) on top of k-epsilon.

## Extension Points

### Adding a New Solver

1. Create solver source file:

```c
// lib/src/solvers/navier_stokes/cpu/solver_mysolver.c
#include "cfd/solvers/navier_stokes_solver.h"
#include <stdlib.h>

static cfd_status_t mysolver_init(ns_solver_t* s, const grid* g,
                                  const ns_solver_params_t* p) {
    // Allocate context, initialize buffers
    return CFD_SUCCESS;
}

static cfd_status_t mysolver_step(ns_solver_t* s, flow_field* f,
                                  const grid* g,
                                  const ns_solver_params_t* p,
                                  ns_solver_stats_t* stats) {
    // Implement time stepping
    return CFD_SUCCESS;
}

static void mysolver_destroy(ns_solver_t* s) {
    // Free the context allocated in init
}

ns_solver_t* create_mysolver(void) {
    ns_solver_t* s = calloc(1, sizeof(ns_solver_t));
    s->name = "mysolver";
    s->init = mysolver_init;
    s->step = mysolver_step;
    s->destroy = mysolver_destroy;
    return s;
}
```

2. Register in `lib/src/api/solver_registry.c`:

```c
cfd_registry_register(registry, "mysolver", create_mysolver);
```

### Adding a New Output Type

1. Add enum value to `output_field_type` in `lib/include/cfd/api/simulation_api.h`
2. Implement writer in `lib/src/io/vtk_output.c` or `lib/src/io/csv_output.c`
3. Handle new type in `lib/src/api/output_registry.c`

## Build System

CMake-based build with options:

| Option | Default | Description |
|--------|---------|-------------|
| `CFD_ENABLE_CUDA` | OFF | Enable GPU solvers |
| `CFD_ENABLE_AVX2` | OFF | Compile AVX2 kernels (required by `*_optimized` solvers) |
| `BUILD_EXAMPLES` | ON | Build example programs |
| `BUILD_TESTS` | ON | Build test executables |
| `CAVITY_FULL_VALIDATION` | OFF | Expensive 129x129 cavity benchmark |
| `ENABLE_ASAN` | OFF | Address sanitizer (GCC/Clang) |
| `ENABLE_UBSAN` | OFF | Undefined-behavior sanitizer (GCC/Clang) |
| `ENABLE_TSAN` | OFF | Thread sanitizer (incompatible with ASan and UBSan) |
| `ENABLE_COVERAGE` | OFF | Code coverage (GCC/Clang) |

### Modular Library Targets

| Library | CMake Target | Contents |
|---------|--------------|----------|
| `cfd_core` | `CFD::Core` | Grid, memory, I/O, status, utilities |
| `cfd_scalar` | `CFD::Scalar` | Scalar CPU solvers |
| `cfd_simd` | `CFD::SIMD` | AVX2/NEON SIMD solvers |
| `cfd_omp` | `CFD::OMP` | OpenMP parallelized solvers |
| `cfd_cuda` | `CFD::CUDA` | CUDA GPU solvers |
| `cfd_api` | `CFD::API` | Solver registry, simulation API, output registry, dispatchers |
| `cfd_library` | `CFD::Library` | Unified library (all backends) |

## Dependencies

- **Required**: C11 compiler, CMake 3.10+
- **Optional**:
  - CUDA Toolkit (for GPU solvers)
  - OpenMP (for parallel solvers, typically bundled with compiler)
  - Unity (for tests, fetched via CMake FetchContent)

## Thread Safety

- `simulation_data` instances are NOT thread-safe across threads
- Each thread must use its own `simulation_data`
- OpenMP solvers handle internal parallelization
- GPU solvers manage CUDA synchronization internally
- Function-static variables are prohibited; use context structs or `_Thread_local`

## See Also

- [Solver Guide](Solver-Guide) - Solver usage
- [Output System](Output-System) - Output configuration
- [Examples](Examples) - Code examples
