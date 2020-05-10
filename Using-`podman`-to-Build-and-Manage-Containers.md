Podman is a container management utility developed by Red Hat. It is intended to be a drop-in replacement for Docker's command-line interface (`docker-cli`). `podman` uses your existing Dockerfile's to build containers.This page has instructions for using the `podman` utility to build, launch, and manage containers.

# Installing `podman`

I followed the instructions from [here](https://computingforgeeks.com/how-to-install-podman-on-ubuntu/). I have included just the steps to install `podman` from the write-up. The source page has additional information that is worth reading. So, in short, do the following:
```Bash
$ # add PPA to the list of repositories
$ sudo apt update
$ sudo apt -y  install software-properties-common
$ sudo add-apt-repository -y ppa:projectatomic/ppa

$ # now install the podman package
$ sudo apt update
$ sudo apt -y install podman

$ # verify the installation
$ podman info

# podman  info
host:
  BuildahVersion: 1.7-dev
  Conmon:
    package: 'cri-o-1.12: /usr/lib/crio/bin/conmon'
    path: /usr/lib/crio/bin/conmon
    version: 'conmon version 1.12.4-dev, commit: '

... and lots more ...
```

Next step is to populate some configuration files. Do the following:

```Bash
$ sudo mkdir -p /etc/containers
$ sudo curl https://raw.githubusercontent.com/projectatomic/registries/master/registries.fedora -o /etc/containers/registries.conf
$ sudo curl https://raw.githubusercontent.com/containers/skopeo/master/default-policy.json -o /etc/containers/policy.json
```

Last step is to try running a container.

```Bash
$ podman  run -it  --rm docker.io/library/alpine /bin/sh
/ #
```

At this point, you have a `root` command prompt inside the Alpine container.

# Building a Container from a Dockerfile with `podman`

The command-line you would use to build the container with `docker` can be used with `podman`.

```Bash
$ podman build --file path/to/Dockerfile --tag your-tag:version path/to/context
```

Assuming you have this repo cloned...

```Bash
$ podman build --file Dockerfile -- your_tag:v001 .
```

# Running a Container
