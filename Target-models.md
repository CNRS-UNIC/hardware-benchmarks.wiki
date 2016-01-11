For each model, we should fork or copy the code, and refactor or adapt it to fit in the benchmark framework - see https://electronicvisions.github.io/hbp-sp9-guidebook/benchmarks.html#benchmarks

Step 1 is to obtain the benchmarks.json file
Step 2 is to define the metrics, and modify the code to output the results.json file

These steps can be done in either order.

- simple f-I curve
    - this repository
- Vogels-Abbott benchmark
    - https://github.com/NeuralEnsemble/PyNN/blob/master/examples/VAbenchmarks.py
- Brunel network (2000)
    - https://github.com/NeuralEnsemble/PyNN/blob/master/examples/brunel.py
- Destexhe (2009)
    - https://bitbucket.org/apdavison/destexhe_jcns_2009
- KTH Layer 2/3 associative memory
    - git@gitviz.kip.uni-heidelberg.de:hbp-sp9-benchmark-model-kthl23
- Bielefeld associative memory
- Potjans-Diesmann
    - https://github.com/OpenSourceBrain/PotjansDiesmann2014
    - https://github.com/NeuralEnsemble/PyNN/tree/master/examples/Potjans2014
- Graz neural sampling
    - git@gitviz.kip.uni-heidelberg.de:hbp-sp9-benchmark-model-neuralsampling.git
- Brighton MNIST olfactory (Schmuker)
    - git@gitviz.kip.uni-heidelberg.de:hbp-sp9-benchmark-model-multivariate.git
- Troyer et al. (1998) visual cortex model
    - https://github.com/OpenSourceBrain/V1NetworkModels
- Kremkow correlated inhibition/excitation
    - git@gitviz.kip.uni-heidelberg.de:model-synfire-ffi.git
