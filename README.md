## Hello 👋

This domain is used for testing as part of a homelab. What testing is being done changes.

### Hardware

Unlikely that this will significantly change, the hardware is made up of:
- 1x <a href=“https://turing.com”>Turing Machines</a> TuringPi2
- 4x <a href=“https://turing.com”>Turing Machines</a> RK1 SoM
- 4x NVMe (one per RK1)
- 1x SSD (connected to the Node 3 SATA controller on the TuringPi2)

### Software

This will change over time but currently:
- Talos
- Kubernetes managed by Flux through a Repo on GitHub
- Slurm via Slinky
- Shared storage using Ceph/NFS
- Authentik for authentication
- LiteLLM for small AI workloads
- Custom written test for a billing solution that allows charging for compute, storage, and tokens
- Connection to Cloudflare and a tunnel back to the hardware which exposes select sites or services
