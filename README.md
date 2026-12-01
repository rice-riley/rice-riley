## Hi, I'm Riley

I'm a software engineer at [NVIDIA](https://github.com/NVIDIA) in Seattle. I studied computer science at Oregon State University, where I focused on cloud and infrastructure development, and that's now what I do full time.

I'm especially interested in the layer between Linux hosts and Kubernetes: the software that configures, updates, and keeps nodes consistent across large clusters. More broadly, I like high-performance computing and large-scale distributed systems. Most of what I write is Go, and I try to do as much of it as I can in the open.

### What I work on

**[NodeWright](https://github.com/NVIDIA/nodewright)** (formerly Skyhook) · maintainer

A Kubernetes operator that acts as a package manager for the hosts in a cluster. Admins declare node OS changes as Kubernetes resources, and NodeWright rolls them out without disrupting the workloads that are running.

- Rewrote the node agent from Python to Go, from the first bootstrap commit through the cutover that removed the Python implementation.
- Added the paused, disabled, waiting, and blocked statuses, the operator's status and state metrics, and the Grafana dashboards that ship with it.
- Wrote the `tuned` and `kdump` packages in [nodewright-packages](https://github.com/NVIDIA/nodewright-packages).

**[GoAnywhere](https://github.com/goriles/goanywhere)** · creator

Generates language bindings for Go libraries. Point it at a Go package and it produces a C shared library or a Python `ctypes` module, so the same code can be called from other languages.

**[dotfiles](https://github.com/rice-riley/dotfiles)** · creator

A small CLI that installs dotfiles from a YAML manifest, published on PyPI as [`dotfiles-installer`](https://pypi.org/project/dotfiles-installer/). The repo also holds my own Neovim, tmux, Zsh, and Ghostty setup.

### Tools

Go · Python · Shell · Kubernetes · Helm · Prometheus · Grafana · Neovim

### Get in touch

[LinkedIn](https://www.linkedin.com/in/riley-rice32/) · [X](https://x.com/rice_riley_59) · [Email](mailto:riceriley59@gmail.com)
