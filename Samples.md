This page describes how to use the provided [Kubeflow pipeline samples](https://github.com/kubeflow/pipelines/tree/master/samples) to create a pipeline for deployment in Kubeflow.

## Setup
* Create a python3 envionronment. 

**Python 3.5 or above is required** and if you don't have Python3 set up, we suggest the following steps
to install [Miniconda](https://conda.io/miniconda.html).
 
In Debian/Ubuntu/[Cloud shell](https://console.cloud.google.com/cloudshell) environment:   
```bash
apt-get update; apt-get install -y wget bzip2
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```
In Windows environment, download the [installer](https://repo.continuum.io/miniconda/Miniconda3-latest-Windows-x86_64.exe) and 
remember to select "*Add Miniconda to my PATH environment variable*" option during the installation.

In Mac environment, download the [installer](https://repo.continuum.io/miniconda/Miniconda3-latest-MacOSX-x86_64.sh) and
run the following command:

```bash
bash Miniconda3-latest-MacOSX-x86_64.sh
```

Then, create a clean python3 envionrment
 
```bash
conda create --name mlpipeline python=3.6
source activate mlpipeline
```
 
If `conda` command is not found, be sure to add the Miniconda path:
 
```bash
export PATH=MINICONDA_PATH/bin:$PATH

```

* Clone the repo. 

* Install DSL library and DSL compiler
 
```bash
pip install https://storage.googleapis.com/ml-pipeline/release/0.0.26/kfp-0.0.26.tar.gz --upgrade
```
After successful installation the command "dsl-compile" should be added to your PATH.

## Compile the samples

The [Kubeflow pipeline samples](https://github.com/kubeflow/pipelines/tree/master/samples) are represented as Python code. To run these samples, you need to compile them, and then upload the output to the Pipeline system from the web UI. 

```bash
dsl-compile --py [path/to/py/file] --output [path/to/output/tar.gz]
```

For example:

```bash
dsl-compile --py [ML_REPO_DIRECTORY]/samples/basic/sequential.py --output [ML_REPO_DIRECTORY]/samples/basic/sequential.tar.gz
```

## Deploy the samples
Upload the generated `.tar.gz` file through the ML pipeline UI.

## Advanced: Build your own components

See the guide to [building your own pipeline components](https://github.com/kubeflow/pipelines/wiki/Build-Your-Own-Component).