# Docker Container Administration

**Deployment, Management, File Integrity, and Troubleshooting on Linux**  
KodeKloud: Nautilus DevOps hands-on labs

![Illustrated penguin-themed Docker administration cover](images/docker-cover.jpg)

## Overview

I completed five separate Docker administration labs in the Nautilus DevOps training environment. The work covered preparing a Linux server for containers, deploying an Nginx web server, removing an unused container, transferring a file into a running container, and recovering a stopped application container.

Each task ended with a check suited to the change: service status after installation, container inventory after removal, hashes after a copy, or an HTTP request after a restart.

**Technologies:** Linux (CentOS Stream 9) · Docker Engine · Docker Compose plugin · Nginx · Docker CLI · SSH · SHA-256 · `systemctl` · `curl`

---

## Lab Environment

| System | Work performed |
|---|---|
| `stapp03`: Application Server 3 | Docker installation and service configuration; encrypted file transfer into `ubuntu_latest` |
| `stapp01`: Application Server 1 | Nginx container deployment; temporary container removal; application-container troubleshooting |
| Jump host | SSH access to the application servers |

![Conceptual map of the five Docker administration exercises grouped by application server](images/docker-lab-overview.jpg)

*The diagram groups the separate exercises by server; it does not represent a combined application.*

## 1. Install and Configure Docker

**Scenario:** The DevOps team needed Docker Engine and Docker Compose available on a CentOS Stream 9 application server before container testing could begin.

On `stapp03`, I configured Docker's repository and installed the container runtime and supporting tools. I then enabled the Docker service and started it immediately.

```bash
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
```

I checked the service and installed command-line tools:

```bash
sudo systemctl status docker
docker --version
docker compose version
```

![Docker service active and Docker Engine and Compose versions displayed in the Linux terminal](images/01-docker-installation.png)

**Result:** `docker.service` was **active (running)** and enabled to start with the system. The installed commands reported **Docker Engine 29.9.2** and **Docker Compose 5.6.1**.

The service and version checks confirmed the installation was ready to use. Compose was installed, but I did not deploy a Compose application.

## 2. Deploy an Nginx Container

**Scenario:** Nautilus needed an Nginx container running on `stapp01` to test a web server deployment.

I launched an Nginx container using the lightweight Alpine-based image, gave it an explicit name, and ran it in detached mode:

```bash
sudo docker run -d --name nginx_1 nginx:alpine
sudo docker ps
```

Docker pulled the image because it was not already available locally. The `docker ps` output showed the container named `nginx_1` running from `nginx:alpine`.

![Nginx Alpine image pulled and nginx_1 shown as running by docker ps](images/02-nginx-running.png)

**Result:** `nginx_1` was **Up 59 seconds**, with `80/tcp` shown in the container's ports column.

Port `80/tcp` was exposed inside the running container. The command did not publish a host port with `-p`. The saved results do not include an external access check.

## 3. Remove an Unused Container

**Scenario:** A temporary container named `kke-container` was no longer required on `stapp01`.

I removed it, then checked the full container inventory (including stopped containers) using an exact-name filter:

```bash
sudo docker rm -f kke-container
sudo docker ps -a --filter "name=^/kke-container$"
```

![Docker confirms kke-container removal and the subsequent filtered list contains no matching container](images/03-container-removal.png)

**Result:** Docker returned the container name after removal, and the filtered list contained no matching container.

The lab required deleting this temporary container. The `-f` option also stops a running container before removing it, so the target and its workload need to be checked before using this command elsewhere.

## 4. Copy a File and Verify Integrity

**Scenario:** The team needed an encrypted file copied from the Linux host on `stapp03` into an existing Ubuntu container without changing its contents.

I copied `nautilus.txt.gpg` to the container's `/tmp/` directory and compared SHA-256 hashes on both sides:

```bash
sudo docker cp /tmp/nautilus.txt.gpg ubuntu_latest:/tmp/
sha256sum /tmp/nautilus.txt.gpg
sudo docker exec ubuntu_latest sha256sum /tmp/nautilus.txt.gpg
```

![Docker copy success and matching SHA-256 hashes for the encrypted file on host and container](images/04-file-integrity.png)

**Result:** Docker reported **2.05 KB copied**, and the source and container copies produced **identical SHA-256 hashes**.

`docker cp` copied the file into the container, and `docker exec` ran the checksum command inside it. The matching hashes confirmed that the contents were unchanged after the copy. Decryption and application processing were outside this task.

## 5. Troubleshoot a Stopped Application Container

**Scenario:** The Nautilus application served through the `nautilus` container was not responding on `localhost:8085` on `stapp01`.

I inspected the container's mount configuration, tested the local HTTP endpoint, and checked its state:

```bash
sudo docker inspect nautilus --format '{{json .Mounts}}'
curl http://localhost:8085/
sudo docker ps -a --filter "name=nautilus"
```

The mount output showed a bind mount from `/var/www/html` on the host to `/usr/local/apache2/htdocs` in the container. The HTTP request returned **connection refused**, while `docker ps -a` showed that `nautilus` was **Exited (0)**.

I started the existing container and repeated the request:

```bash
sudo docker start nautilus
curl http://localhost:8085/
```

![Exited nautilus container identified, restarted, and localhost HTTP response verified](images/05-container-recovery.png)

**Result:** After the start command, the endpoint returned **“Welcome to XFusionCorp Industries!”**

Starting the stopped container restored the local HTTP response. I did not establish why it had exited; the next checks would be its logs and restart policy.

---

## Results

| Exercise | Verified outcome |
|---|---|
| Docker installation | Engine and Compose installed; Docker service running and enabled |
| Nginx deployment | `nginx_1` running from the `nginx:alpine` image |
| Container cleanup | `kke-container` removed; no matching container in follow-up check |
| File transfer | Encrypted file copied; SHA-256 hashes matched |
| Container troubleshooting | Stopped `nautilus` identified; HTTP endpoint responded after starting it |

## Troubleshooting Notes

Docker makes it easier to run applications in isolated containers, but it does not remove the need for Linux administration and troubleshooting. The container may be healthy while its host port is unpublished, or a valid container configuration may still be unavailable because the container is stopped.

Each check answered a specific question. `docker ps` confirmed that Nginx was running; SHA-256 comparisons checked the file contents on the host and in the Ubuntu container. In the final exercise, mount inspection established where the web content came from, the exited state explained the refused connection, and `curl` confirmed that starting the container restored the local service.

**Scope:** These exercises did not implement production orchestration, a deployed Compose stack, high availability, or long-term monitoring.

**Technical areas:** Linux Administration · Docker Engine · Docker CLI · Docker Compose Installation · Nginx Containers · Container Lifecycle · File Transfer · SHA-256 Integrity Verification · Bind Mount Inspection · HTTP Troubleshooting
