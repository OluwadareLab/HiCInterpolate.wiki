# Run HiCInterpolate
## Parameters
* prepare config.yaml file in the config folder with the preferred configuration. Every field is self explainable variable
```
torchrun --standalone --nproc_per_node=2 hicinterpolate.py --distributed --train --test --config config
```
# Output
* <*>.npy, an n x n matrix file that contains Hi-C contact matrix-