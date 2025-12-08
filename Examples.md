# Examples

This page provides a walkthrough of the example programs included with the CFD library.

## Example Programs

| Example | Description | Key Features |
|---------|-------------|--------------|
| `minimal_example` | Simplest possible simulation | Basic API usage |
| `basic_simulation` | Standard simulation workflow | Output registration |
| `solver_selection` | Comparing different solvers | Solver registry, runtime switching |
| `csv_data_export` | CSV output for data analysis | All CSV output types |
| `animated_flow_simulation` | Creating animations | High-frequency output, vortex setup |
| `custom_boundary_conditions` | Flow around obstacles | Manual boundary conditions |
| `custom_source_terms` | Adding energy sources | Source term modification |
| `performance_comparison` | Benchmarking solvers | Performance measurement |
| `runtime_comparison` | CPU vs GPU comparison | GPU acceleration |

## Minimal Example

The simplest way to use the library:

```c
#include "simulation_api.h"
#include <stdio.h>

int main() {
    // Initialize 50x25 grid on [0,1] x [0,0.5]
    SimulationData* sim = init_simulation(50, 25, 0.0, 1.0, 0.0, 0.5);

    // Set run prefix for output organization
    simulation_set_run_prefix(sim, "minimal");

    // Register output every 5 steps
    simulation_register_output(sim, OUTPUT_VELOCITY_MAGNITUDE, 5, "velocity_mag");

    // Run 10 steps
    for (int step = 0; step < 10; step++) {
        run_simulation_step(sim);
        simulation_write_outputs(sim, step);
    }

    free_simulation(sim);
    return 0;
}
```

**Key points:**
- `init_simulation()` creates grid, flow field, and default solver
- `simulation_register_output()` sets up automatic file generation
- `simulation_write_outputs()` writes files at registered intervals

## Basic Simulation

A more complete simulation with progress reporting:

```c
SimulationData* sim_data = init_simulation(100, 50, 0.0, 1.0, 0.0, 0.5);
simulation_set_run_prefix(sim_data, "basic_sim");

// Output every 100 steps
simulation_register_output(sim_data, OUTPUT_VELOCITY_MAGNITUDE, 100, NULL);

for (int iter = 0; iter < sim_data->params.max_iter; iter++) {
    run_simulation_step(sim_data);
    simulation_write_outputs(sim_data, iter);

    if (iter % 100 == 0) {
        printf("Iteration %d: Output written\n", iter);
    }
}

free_simulation(sim_data);
```

## Solver Selection

Demonstrates the pluggable solver architecture:

### Listing Available Solvers

```c
const char* solver_names[10];
int num_solvers = simulation_list_solvers(solver_names, 10);

printf("Available solvers (%d):\n", num_solvers);
for (int i = 0; i < num_solvers; i++) {
    printf("  %d. %s\n", i + 1, solver_names[i]);
}
```

### Creating with Specific Solver

```c
SimulationData* sim = init_simulation_with_solver(
    100, 50, 0.0, 2.0, 0.0, 1.0,
    SOLVER_TYPE_PROJECTION_OPTIMIZED
);
```

### Switching Solvers at Runtime

```c
SimulationData* sim = init_simulation(100, 50, 0.0, 2.0, 0.0, 1.0);

// Run with default solver
for (int step = 0; step < 10; step++) {
    run_simulation_step(sim);
}

// Switch to optimized solver
simulation_set_solver_by_name(sim, SOLVER_TYPE_EXPLICIT_EULER_OPTIMIZED);

// Continue with new solver
for (int step = 10; step < 20; step++) {
    run_simulation_step(sim);
}
```

### Accessing Solver Statistics

```c
run_simulation_step(sim);

const SolverStats* stats = simulation_get_stats(sim);
printf("Max velocity: %.4f\n", stats->max_velocity);
printf("Max pressure: %.4f\n", stats->max_pressure);
printf("Elapsed time: %.2f ms\n", stats->elapsed_time_ms);
```

## CSV Data Export

Shows all CSV output types:

```c
SimulationData* sim = init_simulation(100, 50, 0.0, 2.0, 0.0, 1.0);
simulation_set_run_prefix(sim, "csv_export");

// Time series - global quantities every step
simulation_register_output(sim, OUTPUT_CSV_TIMESERIES, 1, "timeseries");

// Statistics - detailed min/max/avg every 5 steps
simulation_register_output(sim, OUTPUT_CSV_STATISTICS, 5, "statistics");

// Centerline - velocity profiles every 10 steps
simulation_register_output(sim, OUTPUT_CSV_CENTERLINE, 10, "centerline");

// Also VTK for visualization
simulation_register_output(sim, OUTPUT_FULL_FIELD, 20, "flow_field");

for (int step = 0; step < 100; step++) {
    run_simulation_step(sim);
    simulation_write_outputs(sim, step);
}
```

**Generated files:**
- `timeseries.csv`: 100 rows with step, time, max_u, max_v, etc.
- `statistics.csv`: 20 rows with min/max/avg for all fields
- `centerline_NNN.csv`: 10 files with x, u, v, p, rho, T columns

## Animated Flow Simulation

Creates smooth animations with vortex initial conditions:

```c
SimulationData* sim = init_simulation(80, 40, 0.0, 4.0, 0.0, 2.0);
simulation_set_run_prefix(sim, "animated_flow");

// Output every 5 steps for smooth animation
simulation_register_output(sim, OUTPUT_FULL_FIELD, 5, "flow_field");
simulation_register_output(sim, OUTPUT_VELOCITY, 5, "velocity_vectors");

// Setup vortex initial conditions
FlowField* field = sim->field;
Grid* grid = sim->grid;

for (size_t j = 0; j < field->ny; j++) {
    for (size_t i = 0; i < field->nx; i++) {
        size_t idx = j * field->nx + i;
        double x = grid->x[i];
        double y = grid->y[j];

        // Create vortex at (1.0, 1.0)
        double r = sqrt((x - 1.0)*(x - 1.0) + (y - 1.0)*(y - 1.0));
        if (r < 0.6) {
            double theta = atan2(y - 1.0, x - 1.0);
            double strength = 2.0 * exp(-r*r / 0.2);
            field->u[idx] += -strength * sin(theta);
            field->v[idx] += strength * cos(theta);
        }
    }
}

// Run simulation
for (int step = 0; step < 200; step++) {
    run_simulation_step(sim);
    simulation_write_outputs(sim, step);
}
```

## Custom Boundary Conditions

Flow around a cylinder with custom BCs:

```c
// Setup cylinder obstacle
void setup_cylinder_flow(FlowField* field, Grid* grid) {
    double cx = (grid->xmax + grid->xmin) / 2.0;
    double cy = (grid->ymax + grid->ymin) / 2.0;
    double radius = 0.05;

    for (size_t j = 0; j < field->ny; j++) {
        for (size_t i = 0; i < field->nx; i++) {
            double x = grid->xmin + i * (grid->xmax - grid->xmin) / (field->nx - 1);
            double y = grid->ymin + j * (grid->ymax - grid->ymin) / (field->ny - 1);

            double dist = sqrt((x - cx)*(x - cx) + (y - cy)*(y - cy));

            if (dist < radius) {
                size_t idx = j * field->nx + i;
                // No-slip condition inside cylinder
                field->u[idx] = 0.0;
                field->v[idx] = 0.0;
            }
        }
    }
}

// Apply inlet/outlet boundary conditions
void apply_inlet_outlet_bc(FlowField* field) {
    // Inlet (left): fixed velocity
    for (size_t j = 0; j < field->ny; j++) {
        size_t idx = j * field->nx;
        field->u[idx] = 1.0;
        field->v[idx] = 0.0;
    }

    // Outlet (right): zero gradient
    for (size_t j = 0; j < field->ny; j++) {
        size_t idx_out = j * field->nx + (field->nx - 1);
        size_t idx_in = j * field->nx + (field->nx - 2);
        field->u[idx_out] = field->u[idx_in];
        field->v[idx_out] = field->v[idx_in];
    }
}
```

## Performance Comparison

Benchmarking different solvers:

```c
void benchmark_solver(const char* name, const char* type,
                      size_t nx, size_t ny, int iterations) {
    SimulationData* sim = init_simulation_with_solver(
        nx, ny, 0.0, 1.0, 0.0, 0.5, type);

    clock_t start = clock();

    for (int i = 0; i < iterations; i++) {
        run_simulation_step(sim);
    }

    clock_t end = clock();
    double elapsed = (double)(end - start) / CLOCKS_PER_SEC;

    printf("%s: %.3f seconds (%.1f steps/sec)\n",
           name, elapsed, iterations / elapsed);

    free_simulation(sim);
}

int main() {
    size_t nx = 200, ny = 100;
    int iterations = 500;

    benchmark_solver("Basic", SOLVER_TYPE_EXPLICIT_EULER, nx, ny, iterations);
    benchmark_solver("Optimized", SOLVER_TYPE_EXPLICIT_EULER_OPTIMIZED, nx, ny, iterations);
    benchmark_solver("OpenMP", SOLVER_TYPE_EXPLICIT_EULER_OMP, nx, ny, iterations);
    benchmark_solver("Projection", SOLVER_TYPE_PROJECTION, nx, ny, iterations);

    return 0;
}
```

## Direct Solver API

For advanced users who need more control:

```c
#include "solver_interface.h"

// Create solver directly
Solver* solver = solver_create(SOLVER_TYPE_EXPLICIT_EULER);

// Create grid and flow field manually
Grid* grid = grid_create(100, 50, 0.0, 2.0, 0.0, 1.0);
grid_initialize_uniform(grid);

FlowField* field = flow_field_create(100, 50);
initialize_flow_field(field, grid);

// Setup parameters
SolverParams params = solver_params_default();
params.dt = 0.005;
params.max_iter = 1;

// Initialize solver
solver_init(solver, grid, &params);

// Run directly
SolverStats stats = solver_stats_default();
for (int step = 0; step < 100; step++) {
    solver_step(solver, field, grid, &params, &stats);
}

// Cleanup
solver_destroy(solver);
flow_field_destroy(field);
grid_destroy(grid);
```

## Building and Running Examples

After building the library:

```bash
# Windows
cd build/Release
./minimal_example.exe
./basic_simulation.exe
./solver_selection.exe

# Linux/macOS
cd build
./minimal_example
./basic_simulation
./solver_selection
```

Output files are created in `artifacts/output/`.

## See Also

- [Getting Started](Getting-Started) - Build instructions
- [Solver Guide](Solver-Guide) - Solver details
- [Output System](Output-System) - Output configuration
- [Architecture](Architecture) - Library internals
