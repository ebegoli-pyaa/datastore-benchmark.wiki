# The Idea

It all started with me looking for the recent benchmarks on what is the best datastore for basic, single machine analytic tasks involving loading and running aggregate statistics against few, large (1-10GB+), and flat tables.
I want to see if one should use Spark for this, or Postgres, or something else. I could not find a definite answer, so I started looking to try few options out with Postgres first, and then see what is best open source solutions for a single machine and then cluster. 

## Target Datastores

### Postgres 9.4/9.5

1. Plain setup 

2. Basic Optimizations

4. Advanced Optimizations 
 
5. Structural Optimizations

#### References:

### MongoDB

#### References:

[MongoDD real time analytics](https://www.mongodb.com/use-cases/real-time-analytics)

## Test Environments 

### Single Machine

1. Basic EC2

2. High I/O Machine

3. High RAM

4. High I/O and RAM

### Cluster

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

## References

### Open Source and Community Versions of Analytic Databases and Extensions

1. Druid.IO for Analytic Loads, [link](http://druid.io/blog/2011/04/30/introducing-druid.html) 

2. CitusDB cstore_fdw, [link](https://www.citusdata.com/citus-products/cstore-fdw/cstore-fdw-quick-start-guide), [github](https://github.com/citusdata/cstore_fdw)

3. Infobright Community Edition, [link](https://www.infobright.com/index.php/community-2/)