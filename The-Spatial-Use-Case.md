This page explains how to run HyperMapper with the Spatial language (https://github.com/stanford-ppl/spatial). Here Spatial is the program that calls HyperMapper. HyperMapper replies with the points that have to be run by Spatial. Both software are writing on stdio and stdout and following a precise protocol of communication, like explained [here](https://github.com/luinardi/hypermapper_dev/wiki/Client%E2%80%90Server-Mode). This is what in HyperMapper terminology is called "client-server mode". The developer responsible for Spatial is Matt Feldman (mattfel@stanford.edu).

### Setup Spatial

We provide a quick installation setup for HyperMapper here, for more details check the Spatial [repo](https://github.com/stanford-ppl/spatial).

First, install the following Spatial dependencies:
* [Scala SBT](http://www.scala-sbt.org/)
* [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [Integer Set Library](http://isl.gforge.inria.fr/)
* [Git LFS](https://git-lfs.github.com/)

Then, install Spatial and checkout the dse branch: 
```bash
git clone https://github.com/stanford-ppl/spatial.git
cd spatial
git checkout issue140_dse
git submodule update --init
make apps
```

If GitHub throws a permission error while updating the submodules, try [adding or updating your GitHub ssh key](https://help.github.com/en/enterprise/2.18/user/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account).

### Setup HyperMapper

Install HyperMapper following our [installation guide](https://github.com/luinardi/hypermapper_dev/wiki/Install-HyperMapper).

Set the HYPERMAPPER_HOME environment variable:
```bash
export HYPERMAPPER_HOME=/path/to/hypermapper
``` 
This variable is mandatory for this use case, Spatial will use it to call HyperMapper.

Then run one of Spatial's benchmarks with HyperMapper:  
```bash
bin/spatial BlackScholes --hypermapper --sim --vv --fpga=ZCU
```

The supported Spatial benchmarks are:
* BlackScholes
* DotProduct

After the script finishes, the result of the optimization will be saved in `spatial/gen/benchmark/benchmark_output_dse_samples.csv`. E.g., for BlackScholes, the results will be saved in `spatial/gen/blackscholes_output_dse_samples.csv`.