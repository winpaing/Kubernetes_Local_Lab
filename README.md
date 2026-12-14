# Kubernetes Local Lab ☸️

A hands-on Kubernetes lab running on a local Vagrant VM — built to practise cluster
setup and workloads on my own machine, as part of my path from Linux system
administration toward Cloud / DevOps / SRE.

## Lab environment

| Component | Detail |
|---|---|
| Host | MacBook Pro (Intel, 32 GB RAM) |
| VM | Vagrant + VirtualBox, `bento/ubuntu-22.04` |
| VM size | 4 vCPU · 8 GB RAM |
| Private IP | `192.168.58.40` |
| Tooling provisioned | Docker · kubectl · kind · Helm |

The VM is defined in [`Setup/Vagrantfile`](Setup/Vagrantfile) and provisioned by
shell scripts in `Setup/scripts/` (Docker, kubectl, kind and Helm installers),
so the whole lab can be rebuilt from scratch with one command.

## Quick start

```bash
cd Setup
vagrant up          # creates the VM and installs Docker/kubectl/kind/Helm
vagrant ssh         # log in to the lab machine
kind create cluster # spin up a local Kubernetes cluster
kubectl get nodes   # verify the cluster is Ready
```

## What's inside

```
.
├── Setup/
│   ├── Vagrantfile        # VM definition + provisioning
│   ├── scripts/           # docker / kubectl / kind / helm installers
│   └── manifests/         # cluster manifests
├── pod/
│   ├── nginx.yaml         # a bare nginx Pod
│   └── command.txt        # kubectl commands used (run, get, describe, logs…)
└── deployment/
    ├── deployment.yaml    # nginx Deployment, 5 replicas
    └── command.txt        # rollout / scale commands
```

## Exercises so far

1. **Pods** — run a bare nginx Pod, inspect it with `kubectl describe`, read logs,
   export its config (`pod/`).
2. **Deployments** — run nginx as a 5-replica Deployment, watch self-healing when a
   Pod is deleted, scale replicas up/down (`deployment/`).

## Roadmap for this lab

- [ ] Services & Ingress — expose the Deployment properly
- [ ] ConfigMaps & Secrets
- [ ] Persistent volumes
- [ ] Helm chart for the nginx app
- [ ] Multi-node cluster with kubeadm (master + worker)
- [ ] Monitoring with Prometheus + Grafana

## About me

Win Paing Soe — Linux System Administrator with 4+ years in core banking
(Temenos T24, Oracle) and cloud infrastructure, now building toward
Cloud / DevOps / SRE in Japan 🇯🇵

- Portfolio: https://winpaing.github.io
- LinkedIn: https://www.linkedin.com/in/win-paing-soe-b53183100
