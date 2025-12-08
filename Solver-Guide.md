# Solver Guide

This guide covers the available solvers, their characteristics, and how to choose the right one for your simulation.

## Available Solvers

| Solver Type | Description | Best For |
|-------------|-------------|----------|
| `explicit_euler` | Basic explicit Euler method | Learning, debugging, small grids |
| `explicit_euler_optimized` | SIMD-optimized explicit Euler | Large grids on modern CPUs |
| `explicit_euler_omp` | OpenMP-parallelized explicit Euler | Multi-core systems |
| `projection` | Projection method for incompressible flow | Accurate pressure-velocity coupling |
| `projection_optimized` | SIMD-optimized projection method | Production simulations |
| `projection_omp` | OpenMP-parallelized projection | Multi-core production use |
| `explicit_euler_gpu` | GPU-accelerated explicit Euler | Very large grids with NVIDIA GPU |
| `projection_jacobi_gpu` | GPU-accelerated projection | High-performance simulations |

## Solver Selection

### Using the Simulation API

```c
#include "simulation_api.h"

// Option 1: Default solver (explicit_euler)
SimulationData* sim = init_simulation(100, 100, 0.0, 1.0, 0.0, 1.0);

// Option 2: Specify solver at creation
SimulationData* sim = init_simulation_with_solver(
    100, 100, 0.0, 1.0, 0.0, 1.0,
    SOLVER_TYPE_PROJECTION_OPTIMIZED
);

// Option 3: Change solver at runtime
simulation_set_solver_by_name(sim, SOLVER_TYPE_EXPLICIT_EULER_OPTIMIZED);
```

### Listing Available Solvers

```c
const char* solver_names[10];
int count = simulation_list_solvers(solver_names, 10);

printf("Available solvers:\n");
for (int i = 0; i < count; i++) {
    printf("  - %s\n", solver_names[i]);
}
```

### Checking Solver Availability

```c
if (simulation_has_solver(SOLVER_TYPE_EXPLICIT_EULER_GPU)) {
    printf("GPU solver is available\n");
}
```

## Solver Capabilities

Each solver reports its capabilities through flags:

| Capability | Description |
|------------|-------------|
| `SOLVER_CAP_INCOMPRESSIBLE` | Supports incompressible flow |
| `SOLVER_CAP_COMPRESSIBLE` | Supports compressible flow |
| `SOLVER_CAP_TRANSIENT` | Supports transient (time-dependent) problems |
| `SOLVER_CAP_STEADY_STATE` | Supports steady-state solutions |
| `SOLVER_CAP_SIMD` | Uses SIMD (SSE/AVX) optimizations |
| `SOLVER_CAP_PARALLEL` | Supports parallel execution (OpenMP) |
| `SOLVER_CAP_GPU` | Uses GPU acceleration (CUDA) |

### Querying Capabilities

```c
Solver* solver = simulation_get_solver(sim);

if (solver->capabilities & SOLVER_CAP_SIMD) {
    printf("Using SIMD optimizations\n");
}
if (solver->capabilities & SOLVER_CAP_GPU) {
    printf("Using GPU acceleration\n");
}
```

## Solver Statistics

After each step, you can retrieve performance statistics:

```c
run_simulation_step(sim);

const SolverStats* stats = simulation_get_stats(sim);
printf("Iterations: %d\n", stats->iterations);
printf("Residual: %.2e\n", stats->residual);
printf("Max velocity: %.4f\n", stats->max_velocity);
printf("Max pressure: %.4f\n", stats->max_pressure);
printf("CFL number: %.4f\n", stats->cfl_number);
printf("Elapsed time: %.2f ms\n", stats->elapsed_time_ms);
```

## Direct Solver API

For advanced use cases, you can use the solver interface directly:

```c
#include "solver_interface.h"

// Create solver
Solver* solver = solver_create(SOLVER_TYPE_EXPLICIT_EULER);

// Create grid and flow field
Grid* grid = grid_create(100, 50, 0.0, 2.0, 0.0, 1.0);
grid_initialize_uniform(grid);

FlowField* field = flow_field_create(100, 50);
initialize_flow_field(field, grid);

// Initialize solver parameters
SolverParams params = solver_params_default();
params.dt = 0.001;
params.max_iter = 100;

// Initialize solver
solver_init(solver, grid, &params);

// Run steps
SolverStats stats = solver_stats_default();
for (int step = 0; step < 100; step++) {
    solver_step(solver, field, grid, &params, &stats);
}

// Cleanup
solver_destroy(solver);
flow_field_destroy(field);
grid_destroy(grid);
```

## Choosing a Solver

### For Learning and Debugging

Use `explicit_euler` - it's the simplest and easiest to understand.

### For Production (CPU)

- **Small grids (< 200x200)**: `projection` or `explicit_euler`
- **Medium grids (200x200 - 1000x1000)**: `projection_optimized` or `explicit_euler_optimized`
- **Large grids with multi-core CPU**: `projection_omp` or `explicit_euler_omp`

### For High Performance (GPU)

- Requires NVIDIA GPU and CUDA Toolkit
- Use `projection_jacobi_gpu` or `explicit_euler_gpu`
- Best for grids larger than 500x500

### Explicit Euler vs Projection

| Aspect | Explicit Euler | Projection |
|--------|----------------|------------|
| Simplicity | Simpler | More complex |
| Accuracy | Lower | Higher |
| Stability | Conditional (CFL limited) | Better |
| Pressure | Approximate | Exact divergence-free |
| Speed | Faster per step | Slower per step |

## Solver Parameters

Default solver parameters can be customized:

```c
SimulationData* sim = init_simulation(100, 100, 0.0, 1.0, 0.0, 1.0);

// Modify parameters
sim->params.dt = 0.001;           // Time step
sim->params.cfl = 0.2;            // CFL number
sim->params.mu = 0.01;            // Viscosity
sim->params.max_iter = 200;       // Max iterations per step
sim->params.tolerance = 1e-6;     // Convergence tolerance
```

### Default Values

| Parameter | Default | Description |
|-----------|---------|-------------|
| `dt` | 0.001 | Time step size |
| `cfl` | 0.2 | CFL number for stability |
| `gamma` | 1.4 | Specific heat ratio |
| `mu` | 0.01 | Dynamic viscosity |
| `k` | 0.0242 | Thermal conductivity |
| `max_iter` | 100 | Maximum iterations |
| `tolerance` | 1e-6 | Convergence tolerance |

## Performance Tips

1. **Match solver to hardware**: Use SIMD solvers on modern CPUs, GPU solvers on NVIDIA hardware
2. **Use appropriate grid size**: Larger grids benefit more from parallelization
3. **Monitor CFL number**: Keep it below 1.0 for stability
4. **Profile your simulation**: Use solver statistics to identify bottlenecks

## See Also

- [Getting Started](Getting-Started) - Basic usage
- [Output System](Output-System) - Saving simulation results
- [Examples](Examples) - Working code examples
