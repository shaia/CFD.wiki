# Architecture

This page describes the internal architecture of the CFD library.

## Project Structure

```
cfd/
├── lib/
│   ├── include/           # Public header files
│   │   ├── simulation_api.h    # High-level simulation API
│   │   ├── solver_interface.h  # Solver interface and types
│   │   ├── grid.h              # Grid data structures
│   │   ├── output_registry.h   # Output registration API
│   │   ├── derived_fields.h    # Computed field quantities
│   │   ├── vtk_output.h        # VTK file generation
│   │   ├── csv_output.h        # CSV file generation
│   │   └── utils.h             # Utility functions
│   └── src/
│       ├── api/           # API implementations
│       │   ├── simulation_api.c
│       │   ├── solver_registry.c
│       │   └── output_registry.c
│       ├── core/          # Core functionality
│       │   ├── grid.c
│       │   ├── field_ops.c
│       │   ├── derived_fields.c
│       │   └── utils.c
│       ├── io/            # Input/Output
│       │   ├── vtk_output.c
│       │   └── csv_output.c
│       └── solvers/       # Solver implementations
│           ├── cpu/       # Standard CPU solvers
│           ├── simd/      # SIMD-optimized solvers
│           ├── omp/       # OpenMP-parallel solvers
│           └── gpu/       # CUDA GPU solvers
├── examples/              # Example programs
├── tests/                 # Unit tests
└── wiki/                  # Documentation
```

## Component Overview

### Simulation API Layer

The `simulation_api.h` provides the high-level interface:

```
SimulationData
├── Grid*           # Computational mesh
├── FlowField*      # Solution variables (u, v, p, rho, T)
├── SolverParams    # Configuration (dt, CFL, viscosity)
├── Solver*         # Active solver instance
├── SolverStats     # Last step statistics
├── OutputRegistry* # Registered outputs
├── run_prefix      # Output directory prefix
└── current_time    # Accumulated simulation time
```

### Grid System

The `Grid` structure holds mesh information:

```c
typedef struct {
    double* x;      // x-coordinates
    double* y;      // y-coordinates
    double* dx;     // Cell widths in x
    double* dy;     // Cell heights in y
    size_t nx, ny;  // Grid dimensions
    double xmin, xmax, ymin, ymax;  // Domain bounds
} Grid;
```

### Flow Field

Solution variables are stored in `FlowField`:

```c
typedef struct {
    double* u;      // x-velocity
    double* v;      // y-velocity
    double* p;      // pressure
    double* rho;    // density
    double* T;      // temperature
    size_t nx, ny;  // Dimensions
} FlowField;
```

### Solver Interface

The solver system uses a pluggable architecture:

```
Solver (struct)
├── name, description, version
├── capabilities (bitflags)
├── context (opaque solver state)
└── Function pointers:
    ├── init()
    ├── destroy()
    ├── step()
    ├── solve()
    ├── apply_boundary()
    └── compute_dt()
```

### Output Registry

The output system uses a registry pattern:

```
OutputRegistry
└── entries[]
    ├── field_type (VTK or CSV type)
    ├── interval (steps between outputs)
    └── prefix (filename prefix)
```

## Key Patterns

### Factory Pattern (Solver Creation)

Solvers are created through a factory:

```c
// Registration (at library initialization)
solver_registry_register("explicit_euler", create_explicit_euler_solver);
solver_registry_register("projection", create_projection_solver);

// Usage
Solver* solver = solver_create("explicit_euler");
```

### Strategy Pattern (Solver Selection)

Different solvers implement the same interface:

```c
// All solvers implement these operations:
solver_init(solver, grid, params);
solver_step(solver, field, grid, params, stats);
solver_destroy(solver);
```

### Registry Pattern (Output System)

Outputs are registered and automatically processed:

```c
// Register outputs
simulation_register_output(sim, OUTPUT_VELOCITY, 10, "vel");
simulation_register_output(sim, OUTPUT_CSV_TIMESERIES, 1, "ts");

// Automatic processing
simulation_write_outputs(sim, step);  // Writes at correct intervals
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
                  ├── CPU (solver_explicit_euler.c)
                  ├── SIMD (solver_explicit_euler_simd.c)
                  ├── OpenMP (solver_explicit_euler_omp.c)
                  └── GPU (solver_gpu.cu)
```

## Memory Layout

Arrays use row-major ordering:

```
index = j * nx + i

Where:
  i = column index (0 to nx-1)
  j = row index (0 to ny-1)

Physical layout:
  [0,0] [1,0] [2,0] ... [nx-1,0]
  [0,1] [1,1] [2,1] ... [nx-1,1]
  ...
  [0,ny-1] [1,ny-1] ... [nx-1,ny-1]
```

## Solver Implementations

### Explicit Euler (CPU)

Basic time-stepping method:
1. Compute convective fluxes
2. Add diffusive terms
3. Apply source terms
4. Update solution: u^(n+1) = u^n + dt * RHS

### Explicit Euler Optimized (SIMD)

Same algorithm with SIMD optimizations:
- Uses SSE/AVX intrinsics for vectorization
- Processes 4 (SSE) or 8 (AVX) cells simultaneously
- Falls back to scalar code for boundary cells

### Projection Method

Fractional step method for incompressible flow:
1. Compute intermediate velocity (without pressure)
2. Solve pressure Poisson equation
3. Project velocity to divergence-free field

### GPU Solvers

CUDA implementations:
- Data transfer: CPU → GPU at init, GPU → CPU for output
- Grid-stride loops for large domains
- Shared memory for stencil operations

## Extension Points

### Adding a New Solver

1. Create solver source file:
```c
// lib/src/solvers/cpu/solver_mysolver.c

static SolverStatus mysolver_init(Solver* s, const Grid* g, const SolverParams* p) {
    // Allocate context, initialize buffers
}

static SolverStatus mysolver_step(Solver* s, FlowField* f, const Grid* g,
                                   const SolverParams* p, SolverStats* stats) {
    // Implement time stepping
}

Solver* create_mysolver(void) {
    Solver* s = malloc(sizeof(Solver));
    s->name = "mysolver";
    s->init = mysolver_init;
    s->step = mysolver_step;
    // ... set other fields
    return s;
}
```

2. Register in `solver_registry.c`:
```c
solver_registry_register("mysolver", create_mysolver);
```

### Adding a New Output Type

1. Add enum value to `OutputFieldType` in `simulation_api.h`
2. Implement writer in `vtk_output.c` or `csv_output.c`
3. Handle new type in `output_registry.c`

## Build System

CMake-based build with options:

| Option | Default | Description |
|--------|---------|-------------|
| `CFD_ENABLE_CUDA` | OFF | Enable GPU solvers |
| `BUILD_TESTS` | OFF | Build test suite |
| `BUILD_DOCS` | OFF | Generate Doxygen docs |

## Dependencies

- **Required**: C99 compiler, CMake 3.10+
- **Optional**:
  - CUDA Toolkit (for GPU solvers)
  - OpenMP (for parallel solvers)
  - Doxygen (for documentation)
  - Unity (for tests, bundled)

## Thread Safety

- Simulation instances are NOT thread-safe
- Each thread should use its own `SimulationData`
- OpenMP solvers handle internal parallelization
- GPU solvers manage CUDA synchronization internally

## See Also

- [Solver Guide](Solver-Guide) - Solver usage
- [Output System](Output-System) - Output configuration
- [Examples](Examples) - Code examples
