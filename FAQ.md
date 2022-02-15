# The FAQ for ods-pipelines

## Usage questions

### Where can I find templates (formerly Quickstarters)?

Have a look at https://github.com/opendevstack/ods-pipeline/tree/master/test/testdata/workspaces - there you can get inspired how to set up a project for a certain technology (like go, TypeScript, ...)

## Local setup questions

### What tools to I need on my computer?

- [OpenShift client binary](https://cookbook.openshift.org/accessing-an-openshift-cluster/where-can-i-download-the-openshift-command-line-tool.html) (`oc`)
- [Helm](https://helm.sh/docs/intro/install/) (plus the plugins below)
- age
  - Windows & Linux: download from https://github.com/FiloSottile/age/releases
  - MacOS: download from above or run `brew install age` (if you have [Homebrew](https://brew.sh/) installed)
- sops
  - Windows & Linux: download from https://github.com/mozilla/sops/releases
  - MacOS: download from above or run `brew install sops` (if you have [Homebrew](https://brew.sh/) installed)

### What Helm plugins do I need?

- `diff` (install by running `helm plugin install diff`)
- `secrets` (install by running `helm plugin install secrets`)
