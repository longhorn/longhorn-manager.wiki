## Install Dependencies
- ### Go
  Longhorn is built in Go, which can be downloaded here: https://golang.org/dl/. Alternatively, on MacOS it can be installed with [homebrew](https://brew.sh/) using the following command: `brew install go`

  additionally, you should add the gopath bin directory to your path. Add the following to your .bashrc or other shell file
  ```
  export PATH=${GOPATH//://bin:}/bin:$PATH
  ```
- ### Docker
    On MacOS, see https://docs.docker.com/install/#supported-platforms
- ### IDE
  - [vim + vim-go](https://github.com/fatih/vim-go)
  - [GoLand](https://www.jetbrains.com/go/)

## GoLand
### Setup
1. Install Plugins
    1. BashSupport
    2. Kubernetes
    3. Makefile support
2. Tools -> File Watcher
    1. Add `go fmt`.
3. Import Longhorn manager repo.

### Build
1. Select `Edit configuration` for `Run`.
2. Click `template/Makefile`, select `Makefile` in the root directory.
3. Set environment variable with `REPO=<your_dockerhub_name>`, which will generate image with your Dockerhub prefix instead of `rancher`.

### Deploy


