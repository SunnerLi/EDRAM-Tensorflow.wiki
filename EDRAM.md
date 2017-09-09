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
sudo apt-get install luajit
```

2. clone the DeepMind repository and download the data
```
$ git clone https://github.com/ablavatski/mnist-cluttered.git
$ luajit download_mnist.lua
```

3. generate the data
```
luajit mnist_cluttered_gen.lua
python mnist_cluttered.py --path
```

Issue
---

hi