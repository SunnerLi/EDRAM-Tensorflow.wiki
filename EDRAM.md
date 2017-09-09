# EDRAM-Tensorflow
[![Packagist](https://img.shields.io/badge/Tensorflow-1.3.0-yellow.svg)]()
[![Packagist](https://img.shields.io/badge/Tensorlayer-1.6.1-blue.svg)]()

Abstract
---
This is the re-implementation of the original paper - Enriched Deep Recurrent Visual Attention Model. In September 2017, there's only one [implementation](https://github.com/ablavatski/EDRAM) which is written in theano. This repository tries to re-write as the tensorflow version.  

Model Structure
---

...graph...

How to Get Training Data
---
This paragraph arranges the order step how to collect the training data.
To be notice, you should install the **lua** interpreter and **torch** before generating the data.
1. install luajit
```
$ sudo apt-get install luajit
```

2. install torch by the official web steps
(This step might cost some time...)
```
$ git clone https://github.com/torch/distro.git ~/torch --recursive
$ cd ~/torch; bash install-deps;
$ ./install.sh
```

3. Add torch environment PATH
```
$ export LD_LIBRARY_PATH=/home/sunner/torch/install/bin/torch-activate
$ source ~/.bashrc
```

4. clone the DeepMind repository and download the data
```
$ git clone https://github.com/ablavatski/mnist-cluttered.git
$ cd mnist-cluttered
$ luajit download_mnist.lua
```

5. generate the data
```
$ luajit mnist_cluttered_gen.lua
$ python mnist_cluttered.py --path mnist_clusttered.hdf5
```

The mnist_clusttered.hdf5 is the final dataset file.    

Issue
---

hi