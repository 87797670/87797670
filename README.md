## Hello 👋

This domain is used as my test setup on my homelab. What it is used for may change.

### Hardware

- 1x <a href=“https://turing.com”>Turing Machines</a> TuringPi2
- 4x <a href=“https://turing.com”>Turing Machines</a> RK1 SoM
- 4x NVMe (one per RK1)
- 1x SSD (connected to the Node 3 SATA controller on the TuringPi2)

### Software

- Talos
- Kubernetes managed by Flux through a Repo on GitHub
- Slurm via Slinky
- Shared storage using Ceph/NFS
- Authentik for authentication
- LiteLLM for small AI workloads
- Custom written test for a billing solution that allows charging for compute, storage, and tokens


