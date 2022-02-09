**Note:** This feature is still under construction and subject to change.

# Overview
Currently, we offer two implementations for tuning Voyager:
1. [HTCondor](https://research.cs.wisc.edu/htcondor/)
2. [Ray Tune](https://docs.ray.io/en/latest/tune/index.html) (Preferred)

The HTCondor implementation only supports parameter *sweeps*, but is much easier to get up and running (i.e. using a university HTCondor cluster). Ray Tune has some set-up overhead (need to set up a [Ray cluster](https://docs.ray.io/en/latest/cluster/index.html)), but is more flexible and powerful.

Our Ray Tune implementation offers the following features:
1. Tuning many parameters through Bayesian optimization
2. Early stopping for poorly-performing runs
3. Implemented interfaces with Google Cloud Platform

Generally, we recommend using Ray Tune.

# Ray Tune

## Cluster setup

## Configuration

## Usage

# HTCondor

## Sweep setup

## Usage