# Components

Component is a pipeline part that has metadata (name, description), interface (inputs/outputs) and implementation (e.g. Docker container image and command line arguments).

There are multiple ways to author components:

* Wrap an existing Docker container image using [ContainerOp](https://github.com/kubeflow/pipelines/wiki/Build-Your-Own-Component)
* Create a [Lightweight python component](https://github.com/kubeflow/pipelines/wiki/Lightweight-python-components) from a python function
* Build a new Docker container image from a python function.