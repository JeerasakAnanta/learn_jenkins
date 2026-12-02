# learn_jenkins

A small repository for learning [Jenkins](https://www.jenkins.io/) pipelines. It contains a single declarative `Jenkinsfile`.

## Pipeline

The `Jenkinsfile` runs on any available agent and defines three stages:

| Stage  | Command       |
| ------ | ------------- |
| Build  | `make build`  |
| Test   | `make test`   |
| Deploy | `make deploy` |

A `post` section prints a message on success or failure. The commands are placeholders, and the repository has no `Makefile`, so the stages will fail until one is provided or the commands are replaced.

## Usage

1. Create a Pipeline job in Jenkins (or a Multibranch Pipeline) pointing at this repository.
2. Set the script path to `Jenkinsfile`.
3. Provide a `Makefile` with `build`, `test` and `deploy` targets, or edit the `sh` steps in the `Jenkinsfile`.
