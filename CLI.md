# Command Line Interface
This page guides you through the steps to install the Pipelines CLI and provides sample commands.  

## Installing the CLI
Verify that your GOPATH environment variable is set. The CLI will be installed in $GOPATH/bin. If your $GOPATH is not set, the CLI will be installed in the [default Go workspace location](https://golang.org/doc/code.html#GOPATH). The following assumes that $GOPATH is set.   
```bash
$ echo $GOPATH
```
Generate a GitHub personal access token to access the private repository using [these instructions](https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/). Grant your token the "repo" scope. Store the GitHub token in an environment variable: 
```bash
$ GITHUB_TOKEN=<my-github-token>
```
Modify the Git configuration to use the token: 
```bash
$ git config --global url."https://${GITHUB_TOKEN}:x-oauth-basic@github.com/".insteadOf "https://github.com/"
```
Optionally, use the following command to verify that the configuration is set: 
```bash
$ cat ~/.gitconfig
```
Note: if you need to undo this setting at any time, the command to run is:
```bash
$ git config --global --remove-section url."https://${GITHUB_TOKEN}:x-oauth-basic@github.com/"
```
Run the following command to install the CLI: 
```bash
$ go get -u github.com/kubeflow/pipelines/backend/src/cmd/ml
```
Make sure that $GOPATH/bin is in your PATH environment variable: 
```bash
$ export PATH=$GOPATH/bin:$PATH
```

## Configuring kubectl
The CLI uses the kubectl configuration to access your cluster. Verify that kubectl is configured to access the correct cluster using the following command: 
```bash
$ kubectl config current-context
``` 
If the cluster is not the correct one, use the following command to list all the available clusters: 
```bash
$ kubectl config get-clusters
```
Then use the following command to set the correct cluster: 
```bash
$ MY_CLUSTER=<my-cluster-name>
$ kubectl config set-cluster $MY_CLUSTER
```

## Using the CLI
To see the list of available commands: 
```bash
$ ml
This is the command line interface to manipulate pipelines.

Usage:
  ml [command]

Available Commands:
  help        Help about any command
  job         Manages jobs
  pipeline    Manage pipelines
  run         Manage runs

Flags:
      --as string                      Username to impersonate for the operation
      --as-group stringArray           Group to impersonate for the operation, this flag can be repeated to specify multiple groups.
      --certificate-authority string   Path to a cert file for the certificate authority
      --client-certificate string      Path to a client certificate file for TLS
      --client-key string              Path to a client key file for TLS
      --cluster string                 The name of the kubeconfig cluster to use
      --context string                 The name of the kubeconfig context to use
  -d, --debug                          Enable debug mode
  -h, --help                           help for ml
      --insecure-skip-tls-verify       If true, the server's certificate will not be checked for validity. This will make your HTTPS connections insecure
      --kubeconfig string              Path to a kube config. Only required if out-of-cluster
  -n, --namespace string               If present, the namespace scope for this CLI request
      --no-color                       Disable colorized output
  -o, --output string                  Output format. One of: json|yaml|go (default "yaml")
      --password string                Password for basic authentication to the API server
      --request-timeout string         The length of time to wait before giving up on a single server request. Non-zero values should contain a corresponding time unit (e.g. 1s, 2m, 3h). A value of zero means don't timeout requests. (default "0")
      --server string                  The address and port of the Kubernetes API server
      --token string                   Bearer token for authentication to the API server
      --user string                    The name of the kubeconfig user to use
      --username string                Username for basic authentication to the API server
```

To see the list of sub-commands for a command: 

```bash
$ ml help pipeline
Manage pipelines

Usage:
  ml pipeline [command]

Available Commands:
  create       Create a pipeline
  delete       Delete a pipeline
  get          Display a pipeline
  get-manifest Display the manifest of a pipeline
  list         List all pipelines
  upload       Upload a pipeline
``` 

```bash
$ ml help job 
Manages jobs

Usage:
  ml job [command]

Available Commands:
  create      Create a job
  delete      Delete a job
  disable     Disable a job
  enable      Enable a job
  get         Display a job
  list        List all jobs
  list-runs   List all the runs of a job
```

```bash
$ ml help run
Manage runs

Usage:
  ml run [command]

Available Commands:
  get         Display a run
  list        List runs
```
To upload a pipeline (link to a sample yaml: [hello-world.yaml](https://github.com/argoproj/argo/blob/master/examples/hello-world.yaml)): 
```bash
$ ml pipeline upload ./hello-world.yaml
```
To list the available pipelines: 
```bash
$ ml pipeline list
```
To create a job: 
```bash
$ PIPELINE_ID=<my-pipeline-id>
$ JOB_NAME=<my-job-name>
$ ml job create $JOB_NAME --pipeline-id $PIPELINE_ID
```
To list all the jobs: 
```bash
$ ml job list
```
To list all the runs for a job: 
```bash
$ JOB_ID=<my-job-id>
$ ml job list-runs $JOB_ID
```
To get the details about a run: 
```bash
$ RUN_ID=<my-run-id>
$ ml run get $RUN_ID
```
 








