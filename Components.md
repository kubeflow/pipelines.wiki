# Components

Component consists of interface (inputs/outputs), implementation (e.g. Docker container image and command line arguments) and metadata (name, description).

Components can be instantiated inside the [pipeline function](Pipeline) to create tasks.

There are multiple ways to author components:

* Wrap an existing Docker container image using [ContainerOp](https://github.com/kubeflow/pipelines/wiki/Build-Your-Own-Component)
* Create a [Lightweight python component](https://github.com/kubeflow/pipelines/wiki/Lightweight-python-components) from a python function
* Build a new Docker container image from a python function.