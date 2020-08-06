# Environment Setup

## Prerequisites

To run and test the operator locally, you'll need:

* [Go v1.13.x or v0.14.x](https://golang.org/dl/)
> For macOS, you can get [Homebrew](https://brew.sh/) and install by executing `brew update && brew install go`.
* [operator-sdk v0.19.x](https://v0-18-x.sdk.operatorframework.io/docs/install-operator-sdk/).
* An OpenShift 4.x cluster where you have Admin privileges.

## Build and Run

1. Clone this repo's source code.
2. In the repo's root folder, run the following commands:
> * `go mod tidy`
> * `go mod vendor`
3. Retrieve your cluster login command by going to the cluster's OpenShift Web Console. Click on your user name in the top right and then click on `Copy Login Command`. Click `Display Token`, copy the `oc login` command and execute it.
4. In the OpenShift Web Console or via `oc` CLI, create a project for yourself. This is where your CRDs and apps will live.
5. Switch to your new project: `oc project <project-name>`
6. Install the StarterKit CRDs: `oc apply -f deploy/crds/devx.ibm.com_starterkits_crd.yaml`
7. Run the Starter Kit Operator locally: `operator-sdk run local --watch-namespace <project-name>`

# Troubleshooting

If you get an error like `_cgo_export.c:3:10: fatal error: 'stdlib.h' file not found"`, set the following environment variable:

`export SDKROOT="$(xcrun --sdk macosx --show-sdk-path)"`



