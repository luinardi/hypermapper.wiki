This page explains how to run HyperMapper with the Spatial language (https://github.com/stanford-ppl/spatial). Here Spatial is the program that calls HyperMapper. HyperMapper replies with the points that have to be run by Spatial. Both software are writing on stdio and stdout and following a precise protocol of communication, like explained [here](https://github.com/luinardi/hypermapper_dev/wiki/Client%E2%80%90Server-Mode). This is what in HyperMapper terminology is called "client-server mode". The developer responsible for Spatial is Matt Feldman (mattfel@pm.me).

### Setup Spatial

We provide a quick installation setup for HyperMapper here.  We recommend you use the `dse` branch of [spatial-quickstart](https://github.com/stanford-ppl/spatial-quickstart).

First, install the following Spatial dependencies:
* [Scala SBT](http://www.scala-sbt.org/) - `sudo apt-get install sbt`
* [Java JDK 8(http://www.oracle.com/technetwork/java/javase/downloads/index.html) - `sudo apt-get install openjdk-8-jdk`
* [Integer Set Library](http://isl.gforge.inria.fr/) - `sudo apt-get install isl`
* Python 3 - Make sure `python` points to python3 and not python2

Then, install Spatial and checkout the dse branch: 
```bash
git clone https://github.com/stanford-ppl/spatial-quickstart
cd spatial-quickstart
git checkout dse
git submodule update --init
export SPATIAL_HOME=`pwd`
```

If GitHub raises a permission error while updating the submodules, try [adding or updating your GitHub ssh key](https://help.github.com/en/enterprise/2.18/user/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account).

### Setup HyperMapper

Install HyperMapper following our [installation guide](https://github.com/luinardi/hypermapper_dev/wiki/Install-HyperMapper).

Set the HYPERMAPPER_HOME environment variable:
```bash
export HYPERMAPPER_HOME=/path/to/hypermapper
``` 
This variable is mandatory for this use case, Spatial will use it to call HyperMapper.

Then run one of Spatial's benchmarks with HyperMapper:  
```bash
bin/spatial GEMM --hypermapper --synth --vv --fpga=ZCU
```

Spatial apps should live in spatial-quickstart/src/main/scala

After the script finishes, the result of the optimization will be saved in `spatial/gen/<benchmark>/<benchmark>_output_dse_samples.csv`. E.g., for GEMM, the results will be saved in `spatial/gen/GEMM/GEMM_output_dse_samples.csv`.