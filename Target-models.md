For each model, we should fork or copy the code, and refactor or adapt it to fit in the benchmark framework - see https://electronicvisions.github.io/hbp-sp9-guidebook/benchmarks.html#benchmarks

Step 1 is to obtain the benchmarks.json file
Step 2 is to define the metrics, and modify the code to output the results.json file

These steps can be done in either order.

## simple f-I curve

URL: this repository

Metrics: 

- norm difference between simulated and theoretical f-I curves
- build and run times
- energy consumption

## Vogels-Abbott benchmark

URL: https://github.com/NeuralEnsemble/PyNN/blob/master/examples/VAbenchmarks.py

Metrics:

- KS difference between distributions of (a) ISI, (b) CV(ISI), (c) cross-correlation
- build and run times
- energy consumption 

## Brunel network (2000)

URL: https://github.com/NeuralEnsemble/PyNN/blob/master/examples/brunel.py

Metrics:

- as for Vogels-Abbott, for AI, SIfast, SIslow and SR parameter sets

## Destexhe (2009)

URL: https://bitbucket.org/apdavison/destexhe_jcns_2009

Metrics:

- as for Vogels-Abbott
- distribution of up and down states
- power spectrum
- for several parameter sets over the adaption variable
- synptic weight state space

## KTH Layer 2/3 associative memory

URL: git@gitviz.kip.uni-heidelberg.de:hbp-sp9-benchmark-model-kthl23

Metrics:

see Petrovici et al 2014 doi 10.1371/journal.pone.0108590

## Bielefeld associative memory

- https://github.com/hbp-sanncs/pynam

Metrics:

- Information that can be recalled from trained network, in percent. Cf. Andreas Stöckel Master thesis Fig. 5.7
- build and run times
- energy consumption 

## Potjans-Diesmann

URLs:

- https://github.com/OpenSourceBrain/PotjansDiesmann2014
- https://github.com/NeuralEnsemble/PyNN/tree/master/examples/Potjans2014

Metrics:

- layer-specific distributions of ISI, CV, etc.
- ...
- build and run times
- energy consumption

## Graz neural sampling

URL: git@gitviz.kip.uni-heidelberg.de:hbp-sp9-benchmark-model-neuralsampling.git

Metrics:

TODO

## Brighton MNIST olfactory (Schmuker)

URL: git@gitviz.kip.uni-heidelberg.de:hbp-sp9-benchmark-model-multivariate.git

Metrics:

Task 1: (classification on MNIST dataset) classification performance, time taken for build, learn, test phases
Task 2: (variability of neuronal transfer functions) transfer function variability: mean, lower & upper quartiles

## Troyer et al. (1998) visual cortex model

URL: https://github.com/OpenSourceBrain/V1NetworkModels

Metrics: TODO

## Kremkow correlated inhibition/excitation

URL: git@gitviz.kip.uni-heidelberg.de:model-synfire-ffi.git

Metrics:

see Petrovici et al 2014 doi 10.1371/journal.pone.0108590
- stability of pulse propagation, depending on input
