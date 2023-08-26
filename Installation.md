- [Docker](#docker)
- [Docker Compose](#docker-compose)
- [APT (Ubuntu, Debian)](#apt-ubuntu-debian)
- [RPM (CentOS, RHEL)](#rpm-centos-rhel)
- [AUR (Arch Linux)](#aur-arch-linux)
- [Homebrew (macOS, Linux)](#homebrew-macos-linux)
- [Kubernetes](#kubernetes)
- [Manual Installation](#manual-installation)
- [Local Build](#local-build)

## Docker
Run one of the below commands as root or a member of the `docker` group:

#### Watch Locally
The following command will run a container that plays the movie directly in your terminal.

```shell
sudo docker run --rm -it ghcr.io/gabe565/ascii-movie play
```

#### Serve Movie over Telnet and SSH
The following command will run a Telnet server on port `23` and an SSH server on port `2222`.
```shell
sudo docker run --detach --port=22:22 --port=23:23 ghcr.io/gabe565/ascii-movie serve
```

## Docker Compose
First you will need a `docker-compose.yaml` file, such as the [one included in this repo](../blob/main/docker-compose.yaml). Run the below command as root or a member of the `docker` group:
```shell
sudo docker compose up -d
```

## APT (Ubuntu, Debian)

1. If you don't have it already, install the `ca-certificates` package
   ```shell
   sudo apt install ca-certificates
   ```

2. Add gabe565 apt repository
   ```shell
   echo 'deb [trusted=yes] https://apt.gabe565.com /' | sudo tee /etc/apt/sources.list.d/gabe565.list
   ```

3. Update apt repositories
   ```shell
   sudo apt update
   ```

4. Install ASCII Movie
   ```shell
   sudo apt install ascii-movie
   ```

## RPM (CentOS, RHEL)

1. If you don't have it already, install the `ca-certificates` package
   ```shell
   sudo dnf install ca-certificates
   ```

2. Add gabe565 rpm repository to `/etc/yum.repos.d/gabe565.repo`
   ```ini
   [gabe565]
   name=gabe565
   baseurl=https://rpm.gabe565.com
   enabled=1
   gpgcheck=0
   ```

3. Install ASCII Movie
   ```shell
   sudo dnf install ascii-movie
   ```

## AUR (Arch Linux)

Install [ascii-movie-bin](https://aur.archlinux.org/packages/ascii-movie-bin) with your [AUR helper](https://wiki.archlinux.org/index.php/AUR_helpers) of choice.

## Homebrew (macOS, Linux)

Install ASCII Movie from [gabe565/homebrew-tap](https://github.com/gabe565/homebrew-tap):
```shell
brew install gabe565/tap/ascii-movie
```

## Kubernetes

A Helm chart is available to make Kubernetes simplify deployment to Kubernetes.
```shell
helm install ascii-movie oci://ghcr.io/gabe565/charts/ascii-movie
```
For more information, see
[charts.gabe565.com](https://charts.gabe565.com/charts/ascii-movie/) or
[Artifact Hub](https://artifacthub.io/packages/helm/gabe565/ascii-movie).

## Manual Installation

Download and run the [latest release binary](https://github.com/gabe565/ascii-movie/releases/latest) for your system and architecture.

## Local Build
```shell
# Compile the app
go install github.com/gabe565/ascii-movie@latest

# Run the app in your terminal
ascii-movie play

# Or run it as a server
ascii-movie serve

# Now, run `ssh localhost` or `telnet localhost` to watch the movie!
```