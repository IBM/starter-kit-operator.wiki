# Environment Setup

## Pre-requisites

To run and test the operator locally, you'll need:

* An OpenShift 4.x cluster where you have Admin privileges.
* [Go v1.13.x or v1.14.x](https://golang.org/dl/)
> For macOS, you can get [Homebrew](https://brew.sh/) and install by executing `brew update && brew install go`.
* `oc` CLI tool. You can install this by going to your cluster's Administrator Web Console, clicking the (?) button at the top right, and clicking `Command Line Tools`.
* [operator-sdk v0.19.x](https://v0-18-x.sdk.operatorframework.io/docs/install-operator-sdk/).

## Makefile

This project contains a Makefile which can be used with the `make` command line tool to facilitate common tasks. On macOS, if you do not have `make` installed, you can install with Homebrew: `brew install make`.

Execute `make` without any targets to display the help information describing available targets. Many targets can take parameters in the form of `NAME=VALUE` to override defaults. Most targets accept a `NAMESPACE` parameter which should match the project you have set using `oc project`. 

For example, to build the operator image with your own DockerHub image named `jdoe/starter-kit-operator:0.1.0`, execute the following:

`make NAMESPACE=jdoe SKIT_DEPLOYMENT_IMAGE=jdoe/starter-kit-operator:0.1.0 build-image`

Consult the help information for each target to see available parameters. 

When not using the Makefile, make sure to switch to your project first using `oc project <project-name>`.

## Build and Run Locally

1. Clone this repo's source code.
2. In the repo's root folder, run the following commands:
> * `go mod tidy`
> * `go mod vendor`
3. Retrieve your cluster login command by going to the cluster's OpenShift Web Console. Click on your user name in the top right and then click on `Copy Login Command`. Click `Display Token`, copy the `oc login` command and execute it.
4. In the OpenShift Web Console or via `oc` CLI, create a project for yourself. This is where your CRDs and apps will live.
5. Install the StarterKit CRDs: `make NAMESPACE=<project-name> install-local` 
> Without `make`: `oc apply -f deploy/crds/devx.ibm.com_starterkits_crd.yaml`
6. Run the Starter Kit Operator locally: `make NAMESPACE=<project-name> run-local`
> Without `make`: `operator-sdk run local --watch-namespace <project-name>`

## Create a starter kit using your local running operator

This assumes the following:
* You've made a GitHub personal access token as described in the [readme](https://github.com/IBM/starter-kit-operator/blob/master/README.md) 
* You're logged into your OpenShift cluster and switched to your project.
* The operator is running on your local machine.

If you have `make` installed, the easiest way to install a starter kit is by executing:

`make NAMESPACE=<project-name> SKIT_OWNER=<github-id> SKIT_SECRET_KEY_REF_NAME=<secret-name> install-skit`

Otherwise, the following manual steps can be performed:

1. Choose one of the example definitions in the `examples` folder.
2. Change the `owner` field to your GitHub ID where the repo will be created.
3. Optionally change the `name` and `description` fields to the desired repo name and description.
4. Under `secretKeyRef`, change the `name` and `key` fields to match the GitHub token you made earlier.
5. Install the starter kit: `oc apply -f examples/<chosen-yaml-file>`

You should now see some output from the local operator and your app will appear in the Web Console Developer Dashboard under `Topology`.

## Delete a starter kit

This assumes the same setup as when you created the starter kit.

Using `make`, execute the following:

`make NAMESPACE=<project-name> SKIT_OWNER=<github-id> SKIT_SECRET_KEY_REF_NAME=<secret-name> delete-skit`

To delete a starter kit without using `make`, execute `oc delete -f examples/<chosen-yaml-file>`.

Note that this will not delete the GitHub repo that was created. You must manually delete that repo before you can create the same starter kit again or the operator will fail.

Alternatively, you can enable dev mode so that the repo gets deleted automatically when the starter kit is deleted.

1. Ensure your GitHub access token has `delete_repo` privileges.
2. Prior to running the operator locally, set the `DEVX_DEV_MODE` environment variable to `true`.
3. Start the operator locally as described above.

# Troubleshooting

If you get an error on macOS like `_cgo_export.c:3:10: fatal error: 'stdlib.h' file not found"`, set the following environment variable:

`export SDKROOT="$(xcrun --sdk macosx --show-sdk-path)"`



