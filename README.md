# VADWG

**Vagrant · Ansible · Docker · Weave · Go**

A local Infrastructure-as-Code (IaC) environment for running multi-host development and test scenarios on a single machine. Included is a lightweight Go microservice demonstrating cross-host DNS load balancing via Weave Net—and just how small a containerized microservice can be made.

## Cluster Overview

| VM | Private IP | Role |
| :--- | :--- | :--- |
| `ACM` | `10.0.0.4` | Ansible Control Machine (bootstraps Ansible and runs the site playbook) |
| `Target1` | `10.0.0.5` | Build host, local Docker registry (`:5000`), and runs 3 `getip` containers |
| `Target2` | `10.0.0.6` | Application host running 3 `getip` containers |
| `Target3` | `10.0.0.7` | Test host running the load-balancer verification container (`handy_testy`) |

## Prerequisites

- [Vagrant](https://www.vagrantup.com/downloads.html)
- [Vagrant-Cachier plugin](https://github.com/fgrehm/vagrant-cachier)
- [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and the VirtualBox Extension Pack

## Usage

From the repository root, run:

```bash
vagrant up
```

Refer to the [Vagrant documentation](https://www.vagrantup.com/docs/) for additional CLI commands and lifecycle options.

## How It Works

Running `vagrant up` executes the following automated workflow:

1. Spins up 4 Ubuntu 16.04 VMs: an Ansible Control Machine (`ACM`) and 3 target nodes (`Target1`, `Target2`, and `Target3`).
2. Installs and configures Ansible on `ACM`.
3. Executes the Ansible site playbook (`playbooks/site.yml`) against `Target1`, `Target2`, and `Target3`.
4. Installs the Docker engine and applies registry configuration fixes across the targets.
5. Launches a private local Docker image registry on `Target1` (`10.0.0.5:5000`) for storing dev/test images.
6. Installs and launches **Weave Net** (`10.10.0.0/24`) across all targets to provide software-defined container networking and DNS service discovery.
7. Clones the Go source repository on `Target1` and compiles Go `v1.7` by bootstrapping from `v1.4`, enabling clean builds of static Go binaries.
8. Sets up the Go workspace on `Target1` and fetches dependencies (`github.com/gorilla/mux`).
9. Copies the `getip` Go application source into the Go workspace on `Target1`.
10. Compiles `getip` into a compact, statically linked binary (`CGO_ENABLED=0`) serving a REST endpoint (`/getip`) that returns the container's Weave IP.
11. Prepares the Docker build context on `Target1`.
12. Imports an empty Docker base image (`denada`) and packages the static `getip` binary into it.
13. Tags and pushes the `getip` image to the local Docker registry.
14. Pulls and runs 6 `getip` containers from the local registry (3 on `Target1`, 3 on `Target2`), all registered under `loadbalance.weave.local`.
15. Records Weave Net and DNS status logs on all target nodes.
16. Pulls `ubuntu:16.04` on `Target1` and builds a test image containing `curl` and the load-balancing test script (`lb_test.sh`).
17. Tags and pushes the `getip_test` image to the local Docker registry.
18. Pulls and starts the test container (`handy_testy`) on `Target3` and runs `lb_test.sh` to verify load balancing across the cluster.

## Verification & Tests

### 1. Weave Net Status

Weave Net and DNS status logs are written on each target node to:

```text
/var/log/weave_status.log
```

Example output (`Target1`):

```text
        Version: 2.0.5 (up to date; next check at 2017/10/29 22:41:26)

        Service: router
       Protocol: weave 1..2
           Name: ee:3b:55:53:a8:83(vagrant)
     Encryption: disabled
  PeerDiscovery: enabled
        Targets: 0
    Connections: 2 (2 established)
          Peers: 3 (with 6 established connections)
 TrustedSubnets: none

        Service: ipam
         Status: ready
          Range: 10.10.0.0/24
  DefaultSubnet: 10.10.0.0/24

        Service: dns
         Domain: weave.local.
       Upstream: 10.0.2.3, 127.0.0.53
            TTL: 1
        Entries: 6

        Service: proxy
        Address: unix:///var/run/weave/weave.sock

        Service: plugin (legacy)
     DriverName: weave

loadbalance  10.10.0.3       7ac8b3d1c83c ee:3b:55:53:a8:83
loadbalance  10.10.0.1       a565f2878f91 ee:3b:55:53:a8:83
loadbalance  10.10.0.2       c8fa5c2b48af ee:3b:55:53:a8:83
loadbalance  10.10.0.192     049fc0d3ab38 fa:ad:1e:1b:86:c2
loadbalance  10.10.0.193     395daf3c5183 fa:ad:1e:1b:86:c2
loadbalance  10.10.0.194     c8f7ddf8caad fa:ad:1e:1b:86:c2
```

### 2. Load-Balancing Test Output

On `Target3`, attach to the running test container:

```bash
docker exec -ti handy_testy /bin/bash
```

Then inspect `/var/log/lb_test.log`. Typical output confirming round-robin DNS load balancing across all 6 containers on `Target1` and `Target2`:

```text
10.10.0.194

10.10.0.3

10.10.0.193

10.10.0.194

10.10.0.192

10.10.0.3

10.10.0.192

10.10.0.193

10.10.0.1

10.10.0.194

10.10.0.2

10.10.0.192

10.10.0.192

10.10.0.1

10.10.0.3

10.10.0.193

10.10.0.1

10.10.0.1

10.10.0.2

10.10.0.3
```

## Notes

> [!NOTE]
> - Subsequent `vagrant up` runs are significantly faster after the initial build due to local apt package caching.
> - The `vagrant-cachier` plugin is no longer actively maintained, so minor quirks may occasionally appear.
