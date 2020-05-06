# Overview

Docker implements user namespaces (sometimes called "userns") as a security measure. It allows applications within containers to be "jailed" in a way that limits their effects outside the container. In particular, namespaces can be used to segregate the host's superuser (`root` whose UID is always 0) from the container's superuser. Namespaces remap the UID:GID inside the container to different UID:GID outside the container. This means the container's `root` superuser (UID 0) is mapped to a non-privileged user outside the container. Because the normal namespace mapping generates container UID's and GID's above 65365, they are mapped out of the normal host namespace. If the bad guy gets your container, he can't effect much outside the container.

Note: The page assumes you are using Docker 19.03.8 / 1.13.1 on Ubuntu 18.04 LTS to host your Docker containers. The Ubuntu OS can be on the host system, in a VM, or on a server. If you use something else as your host, say CentOS 7, your mileage may vary.

# Limitations

Like everything in life, user namespaces have their limitations. The primary limitation impacting our project has to do with mounted volumes.

We use the `toolset` container to build our system. The container is launched with the user's repository mapped into the container. That means the container can "see" the user's repository. It also allows the container to write files (object files, binaries, libraries, etc.) back into the repository in the host's file system. With namespaces turned on, the UID:GID of `user` inside the container does not match the UID:GID on the host system. This means the container cannot write files into the repository in the host filesystem.

# Enabling User Namespaces

To enable user namespaces, there are a few configuration things you need to do.

1. Add an `userns-remap`  entry to the Docker daemon config file located at `/etc/docker/daemon.json`. Replace user  with the user ID the docker containers map to or use default  to get the Docker system default account.

```Bash
{
        "features": { "buildkit": true },
        "userns-remap" : "user"
}
```

2. Configure the entries in `/etc/subuid` and `/etc/subgid`. Each entry is a triple containing a string and two integers of the form user-id-name:starting-id-number:max-user-ids . For example, `user:100000:65536`.

3. Restart the Docker daemon using the following.

```Bash
user@antivenin:/etc/docker$ sudo systemctl stop docker
user@antivenin:/etc/docker$ sudo systemctl start docker
user@antivenin:/etc/docker$ sudo systemctl status docker
● docker.service - Docker Application Container Engine
   Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: enabled)
   Active: active (running) since Fri 2020-05-01 14:21:02 CDT; 38s ago
     Docs: https://docs.docker.com
 Main PID: 10425 (dockerd)
    Tasks: 17
   CGroup: /system.slice/docker.service
           └─10425 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
 
May 01 14:21:02 antivenin dockerd[10425]: time="2020-05-01T14:21:02.613833324-05:00" level=warning msg="Y
May 01 14:21:02 antivenin dockerd[10425]: time="2020-05-01T14:21:02.613837790-05:00" level=warning msg="Y
May 01 14:21:02 antivenin dockerd[10425]: time="2020-05-01T14:21:02.613842044-05:00" level=warning msg="Y
May 01 14:21:02 antivenin dockerd[10425]: time="2020-05-01T14:21:02.614089626-05:00" level=info msg="Load
May 01 14:21:02 antivenin dockerd[10425]: time="2020-05-01T14:21:02.720658328-05:00" level=info msg="Defa
May 01 14:21:02 antivenin dockerd[10425]: time="2020-05-01T14:21:02.832681073-05:00" level=info msg="Load
May 01 14:21:02 antivenin dockerd[10425]: time="2020-05-01T14:21:02.855944247-05:00" level=info msg="Dock
May 01 14:21:02 antivenin dockerd[10425]: time="2020-05-01T14:21:02.856007561-05:00" level=info msg="Daem
May 01 14:21:02 antivenin dockerd[10425]: time="2020-05-01T14:21:02.868083770-05:00" level=info msg="API
May 01 14:21:02 antivenin systemd[1]: Started Docker Application Container Engine.
```

# Sample Run

```Bash
user@antivenin:~/Documents/my-make-things$ docker run --rm -it -v $PWD:$PWD neocliff/toolset:u18.04v010
user@05fcdfa6f06d:~$ whoami
user
user@05fcdfa6f06d:~$ id
uid=1000 (user) gid=1000 (user) groups=1000(user)
user@05fcdfa6f06d:~$ cd Documents/
user@05fcdfa6f06d:~/Documents$ cd my-make-things/
user@05fcdfa6f06d:~/Documents/my-make-things$ ls
Dockerfile  Dockerfile.alp  Dockerfile.lint  LICENSE  README.md  build_system  docs  src  system_config
user@05fcdfa6f06d:~/Documents/my-make-things$ touch my.file
touch: cannot touch 'my.file': Permission denied
user@05fcdfa6f06d:~/Documents/my-make-things$
```