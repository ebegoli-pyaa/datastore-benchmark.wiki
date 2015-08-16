# The Idea

It all started with me looking for the recent benchmarks on what is the best datastore for basic, single machine analytic tasks involving loading and running aggregate statistics against few, large (1-10GB+), and flat tables.
I want to see if one should use Spark for this, or Postgres, or something else. I could not find a definite answer, so I started looking to try few options out with Postgres first, and then see what is best open source solutions for a single machine and then cluster. 

## Target Datastores

### Postgres 9.4/9.5

1. Plain setup 

2. Basic Optimizations

4. Advanced Optimizations 
 
5. Structural Optimizations

## Test Environments 

1. Basic EC2

2. High I/O Machine

3. High RAM

4. High I/O and RAM

## Benchmarks - Data and Analysis

### Dataset

#### Encounter Dataset

1. Patient Table

Size: 

2. Physician
Size:

3. Facility
Size:

4. Encounter

### Queries

## Results

## Future Work