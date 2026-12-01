# MicroVMs

Research report, December 2026. Related notes: [containers.md](containers.md), [docker.md](docker.md),
[kubernetes.md](kubernetes.md), [linux.md](linux.md), [cloud-computing.md](cloud-computing.md),
[ai-security.md](ai-security.md), [coding-agents-in-large-codebases.md](coding-agents-in-large-codebases.md).

## Contents

- [1. What this report covers](#1-what-this-report-covers)
- [2. Summary](#2-summary)
- [3. What a microVM is](#3-what-a-microvm-is)
- [4. How a microVM differs from containers and gVisor](#4-how-a-microvm-differs-from-containers-and-gvisor)
- [5. Virtual machine monitors](#5-virtual-machine-monitors)
- [6. Runtimes and integrations built on microVMs](#6-runtimes-and-integrations-built-on-microvms)
- [7. Snapshots and fast start](#7-snapshots-and-fast-start)
- [8. Managed microVM services](#8-managed-microvm-services)
- [9. Side-by-side comparison](#9-side-by-side-comparison)
- [10. Worked capital markets scenarios](#10-worked-capital-markets-scenarios)
- [11. Selection risks and checklist](#11-selection-risks-and-checklist)
- [Resources](#resources)

## 1. What this report covers

- This report explains what a microVM is, how it compares with containers and with user-space kernels, and which products implement it.
  - Each virtual machine monitor and each runtime is described with the same structure: how it works, strengths, weaknesses, cost, and an example.
  - The report closes with a comparison table, capital markets scenarios where a microVM fits and where it does not, and a selection checklist.
- Most published comparisons in this area are written by vendors that sell sandboxes, such as Northflank, Fly.io, Modal, Vercel and E2B.
  - Boot times and overhead percentages quoted below are vendor-reported or single-machine measurements unless the bullet says otherwise.
  - Those numbers depend on hardware, guest kernel configuration and memory size, so they are not directly comparable with each other and should be checked in a proof of concept.

## 2. Summary

- A microVM is a hardware-virtualised machine with a deliberately small device model, which lets it start in roughly a tenth of a second and use a few megabytes of host memory beyond the guest's own allocation.
  - It gives each workload its own guest kernel, so a kernel exploit inside the workload does not directly compromise the host kernel, which is the main weakness of ordinary containers.
  - It gives up most of the hardware a general-purpose VM offers, such as BIOS, PCI devices on some monitors, USB, GPUs and non-Linux guests.
- Firecracker is the most widely deployed microVM monitor.
  - AWS built it for Lambda and Fargate, and it now also backs Bedrock AgentCore Runtime, Aurora DSQL query processors and the Lambda MicroVMs product that became generally available in June 2026.
  - Vercel Sandbox, E2B, Fly.io and DoorDash's internal agent platform also run on Firecracker, according to their own descriptions or secondary reports.
- Cloud Hypervisor is the usual choice when a workload needs CPU or memory hotplug, device passthrough such as GPUs, or confidential computing, and it boots somewhat slower than Firecracker.
- Kata Containers is the usual way to use microVMs from Kubernetes, because it presents a VM-backed pod through the standard container runtime interface.
- gVisor is not a microVM, but it is the main alternative for isolating untrusted code.
  - It intercepts system calls in a user-space kernel, so it runs on hosts without KVM, and it trades some compatibility and I/O performance for that portability.
- The main growth in microVM use during 2025 and 2026 came from sandboxes for AI agents that execute generated code.
  - Most guidance from vendors and from published studies treats a shared-kernel container as insufficient for code an agent writes, and treats a microVM as the default boundary.
  - A sandbox also needs network egress control and filesystem limits, because a strong isolation boundary does not stop a workload from sending data to the internet if the network is open.

## 3. What a microVM is

- A microVM is a virtual machine run by a minimal virtual machine monitor (VMM) on top of a hardware hypervisor such as Linux KVM.
  - The CPU's virtualisation extensions (Intel VT-x or AMD-V, and the ARM equivalents) enforce the boundary between guest and host, as they do for any VM.
  - The VMM emulates only a handful of devices, usually virtio network, virtio block storage, a vsock channel to the host, a serial console and an entropy source.
  - The guest typically boots a Linux kernel directly, without firmware or a bootloader, which removes most of the time a normal VM spends starting.
- The design goal is to keep the security properties of a VM while approaching the density and start-up time of a container.
  - The [Firecracker paper (NSDI 2020)](https://www.usenix.org/conference/nsdi20/presentation/agache) states targets of under 125 ms to reach guest user space, under 5 MiB of VMM memory overhead per microVM, and up to 150 microVM creations per second per host.
  - The 125 ms figure measures the guest boot after the VMM is configured, and the 5 MiB figure excludes guest memory, as a [study of Firecracker](https://arxiv.org/abs/2005.12821) points out.
- A smaller device model matters for security as well as speed.
  - Most VM escape vulnerabilities historically sit in emulated devices, so emulating fewer devices in a memory-safe language reduces the code an attacker can reach.
  - Firecracker, Cloud Hypervisor, crosvm and libkrun are all written in Rust, and several of them share components through the [rust-vmm](https://github.com/rust-vmm) project.
- The term "microVM" also appears in QEMU, where `microvm` is a machine type modelled on Firecracker that uses virtio-mmio devices and no PCI bus by default ([QEMU docs](https://www.qemu.org/docs/master/system/i386/microvm.html)).

## 4. How a microVM differs from containers and gVisor

- **Containers.**
  - A container is a set of Linux processes isolated with namespaces, cgroups, capabilities and seccomp, and every container on a host shares the host kernel.
  - The benefit is that containers start in milliseconds, add almost no memory overhead and run any Linux binary with native system call performance.
  - The limitation is that a single kernel vulnerability reachable from inside a container can compromise the host and every other tenant on it, so containers are a weak boundary for untrusted code.
- **gVisor.**
  - gVisor runs a user-space kernel, called the Sentry and written in Go, that implements the Linux system call interface and handles the workload's system calls itself ([gVisor docs](https://gvisor.dev/docs/)).
  - Its default platform, [Systrap](https://gvisor.dev/blog/2023/04/28/systrap-release/), redirects system calls with seccomp and does not need hardware virtualisation, so it runs on cloud VMs and CI runners that lack nested virtualisation.
  - The limitation is that some less common system calls and `/proc` behaviours are not implemented or behave differently, and syscall-heavy or I/O-heavy workloads pay more overhead than in a microVM. Vendor estimates of that overhead range from about 5% to 30% and are not controlled benchmarks.
  - A peer-reviewed comparison ([Anjali et al., VEE 2020](https://pages.cs.wisc.edu/~swift/papers/vee20-isolation.pdf)) found that neither gVisor nor Firecracker was fastest on all workloads, with Firecracker showing higher network latency and gVisor slower on memory management and network streaming.
- **MicroVMs.**
  - A microVM gives each workload its own guest kernel behind a hardware boundary, so the attack surface toward the host is the VMM and KVM rather than the full host kernel.
  - The cost is a guest kernel per workload, a start-up time in the tens to hundreds of milliseconds rather than single milliseconds, and a requirement for KVM on the host.
  - In cloud environments this usually means bare-metal instances or instances that support nested virtualisation.
- **Full VMs.**
  - A conventional VM under QEMU, VMware or Hyper-V supports any guest operating system and almost any device, and it takes seconds to boot and hundreds of megabytes of overhead.
  - It remains the right choice for Windows guests, GPU-heavy desktops and workloads that need legacy hardware.
- **Unikernels.**
  - A unikernel such as [Unikraft](https://unikraft.org/) compiles the application and a minimal kernel into one image that runs directly on a microVM monitor, which reduces boot time and footprint further.
  - The limitation is that applications often need to be rebuilt for the unikernel, and debugging and tooling are less mature than for Linux guests.

## 5. Virtual machine monitors

### 5.1 Firecracker

- **How it works.**
  - [Firecracker](https://firecracker-microvm.github.io/) is a VMM written in Rust by AWS and open-sourced in November 2018 under the Apache 2.0 licence. It started as a fork of Google's crosvm.
  - Each microVM is one Firecracker process, configured through a REST API on a Unix socket, which exposes virtio-net, virtio-block, vsock, a balloon device, an entropy device and a serial console.
  - A companion binary called the jailer places the Firecracker process in a chroot, its own namespaces and cgroups, and applies a strict seccomp filter by default ([production host setup](https://github.com/firecracker-microvm/firecracker/blob/main/docs/prod-host-setup.md)).
  - It has built-in rate limiters for network and block I/O per microVM, and it supports [snapshot and restore](https://github.com/firecracker-microvm/firecracker/blob/main/docs/snapshotting/snapshot-support.md).
- **Strengths.**
  - It has the longest production record of any microVM monitor, running Lambda and Fargate at very large scale since 2018.
  - Its device model is the smallest of the general options, which keeps the reachable attack surface small.
  - Snapshot restore and copy-on-write memory sharing between clones make very fast starts possible, which AWS uses for Aurora DSQL, where each SQL transaction runs in its own query processor VM ([Marc Brooker, "Seven Years of Firecracker"](https://brooker.co.za/blog/2025/09/18/firecracker)).
- **Weaknesses.**
  - It runs only Linux guests and offers no GPU or general device passthrough, so it does not suit GPU workloads.
  - It is a building block rather than a platform, and the user must provide networking (tap devices, IP allocation), root filesystem images, orchestration and image distribution.
  - Its Kubernetes integration through Kata Containers is listed as only partially compatible with the container runtime interface in [Kata's hypervisor table](https://github.com/kata-containers/kata-containers/blob/main/docs/hypervisors.md).
  - It has had vulnerabilities, as any VMM does. A secondary report describes CVE-2026-5747, a virtio initialisation flaw patched in v1.15.1 and v1.14.4 ([AWS Builder Center](https://builder.aws.com/content/32UgWHH0glOmtSkkAFjjoLu9Jfj/aws-lambda-microvms-aws-turned-its-best-kept-infrastructure-secret-into-a-product)).
- **Cost.**
  - The software is free, and the cost is the engineering effort to build networking, image pipelines and scheduling around it, plus hosts with KVM.
- **Recent changes.**
  - According to the same secondary report, v1.15 (March 2026) added a VMClock device that tells guest applications they were restored from a snapshot, and v1.16 (June 2026) fixed a kvm-clock bug. These details should be confirmed in the [release notes](https://github.com/firecracker-microvm/firecracker/releases).
- **Example.**
  - A firm that lets quantitative researchers submit Python backtests through a web portal can run each submission in a Firecracker microVM restored from a snapshot with the Python environment already loaded, then discard the VM when the run completes.

### 5.2 Cloud Hypervisor

- **How it works.**
  - [Cloud Hypervisor](https://www.cloudhypervisor.org/) is a Rust VMM started by Intel and now hosted by the Linux Foundation, and it is built from rust-vmm components.
  - It targets modern cloud workloads and supports PCI devices, VFIO passthrough, vhost-user devices, CPU and memory hotplug, and Windows guests as well as Linux.
- **Strengths.**
  - It covers most cases Firecracker leaves out, such as GPU passthrough and resizing a running VM, while staying much smaller than QEMU.
  - It supports Intel TDX for confidential VMs, and it is one of the main hypervisors used by Kata Containers.
  - Northflank uses Kata with Cloud Hypervisor for its CPU sandboxes, and a Northflank article reports that Fly.io uses it for GPU machines ([Northflank](https://northflank.com/blog/firecracker-vs-cloud-hypervisor)).
- **Weaknesses.**
  - It boots somewhat slower than Firecracker, with vendor articles giving roughly 200 ms against about 125 ms.
  - It has no built-in I/O rate limiting comparable to Firecracker's.
  - The larger device model increases the code an attacker can reach compared with Firecracker.
- **Cost.**
  - The software is free under Apache 2.0 and BSD licences, and the integration effort is similar to Firecracker's unless it is used through Kata.
- **Example.**
  - A risk analytics team that runs GPU-accelerated Monte Carlo simulations for different business units can give each unit an isolated Cloud Hypervisor VM with a passed-through GPU, which Firecracker cannot provide.

### 5.3 QEMU with the microvm machine type

- **How it works.**
  - QEMU is the general-purpose open-source emulator and VMM written in C, and its `microvm` machine type strips the virtual hardware down to virtio-mmio devices and direct kernel boot.
- **Strengths.**
  - It is the most mature and widely packaged VMM, with the broadest device and guest support, and Kata rates it as its most complete hypervisor.
  - Teams that already operate QEMU or libvirt can adopt the microvm machine type without a new toolchain.
- **Weaknesses.**
  - QEMU is a large C codebase with many emulated devices, which gives it the largest attack surface of the options here.
  - A vendor comparison reports the microvm machine type booting roughly three times slower than Firecracker ([Northflank](https://northflank.com/blog/firecracker-vs-qemu)), although that figure is not an independent benchmark.
- **Cost.**
  - The software is free, and operational knowledge of QEMU is widely available.
- **Example.**
  - A firm with an existing libvirt estate that wants faster test environments for its settlement engine can use QEMU microvm guests without changing its tooling.

### 5.4 crosvm

- **How it works.**
  - [crosvm](https://crosvm.dev/) is Google's Rust VMM for ChromeOS, where it runs Linux and Android environments, and it also underpins the Android Virtualization Framework.
- **Strengths.**
  - It isolates each virtual device in its own sandboxed process, which limits the damage from a device bug.
- **Weaknesses.**
  - Its design priorities are client devices rather than multi-tenant servers, and it has little server-side ecosystem.
- **Cost.**
  - The software is free, and it is rarely the practical choice outside Google's platforms.

### 5.5 libkrun

- **How it works.**
  - [libkrun](https://github.com/containers/libkrun) is a Rust library, maintained under the containers organisation associated with Red Hat, that embeds a VMM inside the calling process through a C API.
  - It runs on Linux with KVM and on macOS with Hypervisor.framework, and it uses a scheme called Transparent Socket Impersonation so the guest can use the host's network without tap devices.
  - [crun](https://github.com/containers/crun) can use it to run a container inside a microVM, and [krunvm](https://github.com/containers/krunvm) and krunkit use it to create microVMs from OCI images.
- **Strengths.**
  - It makes VM isolation available to Podman users with a small change to the runtime, and it supports GPU acceleration on macOS through Venus.
- **Weaknesses.**
  - It is designed for running a single workload in a VM rather than for a large multi-tenant fleet, and it has less production history than Firecracker.
- **Cost.**
  - The software is free.

### 5.6 Apple Containerization

- **How it works.**
  - Apple's [Containerization](https://github.com/apple/containerization) Swift package, announced at WWDC 2025, runs each Linux container in its own lightweight VM using Virtualization.framework on Apple silicon, and the [container](https://github.com/apple/container) command-line tool is built on it.
- **Strengths.**
  - It gives each container on a Mac its own kernel and IP address, rather than placing all containers inside one shared Linux VM as Docker Desktop does.
- **Weaknesses.**
  - It runs only on macOS with Apple silicon and is a developer tool rather than a server platform.

## 6. Runtimes and integrations built on microVMs

### 6.1 Kata Containers

- **How it works.**
  - [Kata Containers](https://katacontainers.io/) is an OpenInfra Foundation project, formed in 2017 from Intel Clear Containers and Hyper runV, that runs each Kubernetes pod inside a lightweight VM.
  - It implements the container runtime interface through a containerd shim, and Kubernetes selects it per pod through a [RuntimeClass](https://kubernetes.io/docs/concepts/containers/runtime-class/).
  - It can use QEMU, Cloud Hypervisor, Firecracker, or Dragonball, a VMM built into its Rust runtime ([Kata virtualisation design](https://github.com/kata-containers/kata-containers/blob/main/docs/design/virtualization.md)).
- **Strengths.**
  - Developers keep normal container images and Kubernetes manifests, and the platform team chooses the isolation level per workload.
  - It is the basis of the [Confidential Containers](https://confidentialcontainers.org/) project, which runs pods in AMD SEV-SNP or Intel TDX trusted execution environments with remote attestation, and Red Hat OpenShift sandboxed containers and NVIDIA's confidential GPU offering both build on it.
- **Weaknesses.**
  - Each pod carries a guest kernel and an agent, which adds memory and start-up time, with vendor articles quoting roughly 200 ms per pod.
  - Some Kubernetes features behave differently inside a VM, for example host-path volumes, privileged containers and certain networking plugins, and these need testing.
  - Worker nodes need KVM, which in public clouds usually means bare-metal or nested-virtualisation instance types that cost more.
- **Cost.**
  - The software is free, and the main costs are larger or bare-metal nodes and the testing needed to validate workloads under the VM runtime.
- **Example.**
  - A bank running a shared Kubernetes platform can schedule third-party vendor analytics containers under a Kata RuntimeClass, while internal services continue to use the default runtime.

### 6.2 firecracker-containerd and similar shims

- **How it works.**
  - [firecracker-containerd](https://github.com/firecracker-microvm/firecracker-containerd) lets containerd start containers inside Firecracker microVMs, and Weaveworks' Flintlock offered a similar service for managing microVM fleets.
- **Strengths.**
  - They offer a lower-level path than Kata for teams that want Firecracker specifically and do not need full Kubernetes compatibility.
- **Weaknesses.**
  - They have smaller communities than Kata, and activity on some of them has declined, so maintenance status should be checked before adoption.

## 7. Snapshots and fast start

- **How it works.**
  - A snapshot saves a microVM's memory and device state to files after the guest has booted and the application has initialised, and a restore maps those files back into a new VM.
  - Restored VMs can share unmodified memory pages copy-on-write, so many clones of one snapshot use little extra memory until they write.
  - The Firecracker documentation recommends taking snapshots only after the guest kernel has booted.
- **Strengths.**
  - Restore skips kernel boot and application start-up, so a sandbox with a loaded Python interpreter and libraries can be ready in tens of milliseconds rather than seconds.
  - A single-machine measurement reports a Firecracker cold boot of about one second for a full sandbox image and a restore of about 28 ms ([dev.to](https://dev.to/adwitiya/how-i-built-sandboxes-that-boot-in-28ms-using-firecracker-snapshots-i0k)), and Vercel has described its own work on snapshot restore speed ([Vercel](https://vercel.com/blog/optimizing-vercel-sandbox-snapshots)).
- **Weaknesses.**
  - Every clone starts with the same memory, including random number generator state, cryptographic keys, TCP sequence numbers and clock values, unless the guest is told it was restored and reseeds them. This is the reason for Firecracker's VMClock device and for the extra plumbing Brooker's post describes.
  - Snapshots are large files that must be stored and moved to each host, which adds storage and network cost.
  - Snapshots are tied to a VMM version and CPU type, so upgrades and mixed host fleets need care.

## 8. Managed microVM services

- **AWS Lambda MicroVMs.**
  - AWS made [Lambda MicroVMs](https://aws.amazon.com/lambda/lambda-microvms/) generally available in June 2026 as isolated compute environments for user-supplied and AI-generated code ([announcement](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-lambda-microvms)).
  - A microVM can live for up to eight hours in total, counting both running and suspended time, and each launch resumes from a pre-initialised snapshot.
  - Billing is per second for vCPU and memory, with memory provisioned at 2 GB per vCPU, plus charges for snapshot storage, snapshot operations and data transfer.
  - At launch it was reported to support only ARM64 (Graviton) in five regions, and one hands-on test measured about 12 seconds to reach the running state and 911 ms for the first request from a snapshot ([dev.to](https://dev.to/aws-builders/aws-lambda-microvms-i-tested-the-new-stateful-serverless-primitive-40jf)). These figures come from secondary sources and early testing.
- **AWS Bedrock AgentCore Runtime.**
  - AgentCore Runtime gives each agent session its own Firecracker microVM for up to eight hours and terminates it when the session ends, using in-place CPU and memory resizing to keep idle sessions cheap ([Brooker](https://brooker.co.za/blog/2025/09/18/firecracker)).
- **Agent sandbox vendors.**
  - [E2B](https://e2b.dev/) runs each session in a Firecracker microVM and is designed for agents that need to keep execution state between calls.
  - [Vercel Sandbox](https://vercel.com/docs/vercel-sandbox) runs each sandbox in a Firecracker microVM with its own filesystem and network.
  - [Fly.io](https://fly.io/) runs Machines and its persistent Sprites product on Firecracker.
  - [Northflank](https://northflank.com/) uses Kata Containers with Cloud Hypervisor for CPU sandboxes and gVisor for GPU sandboxes.
  - [Modal](https://modal.com/) uses gVisor for most compute and has described offering VM-based sandboxes as well.
- **Strengths.**
  - Managed services remove the work of building networking, image pipelines, snapshot storage and scheduling.
- **Weaknesses.**
  - The customer depends on the provider's description of its isolation, egress controls and data retention, and most of these descriptions are marketing pages rather than audited specifications.
  - Data leaves the firm's environment unless the provider offers deployment inside the customer's cloud account, which is often a requirement for regulated firms.
- **Cost.**
  - These services bill per second of vCPU and memory, usually at a premium over raw compute, and the comparison with self-hosting depends on volume and on the engineering cost of building the platform.

## 9. Side-by-side comparison

| Option | Isolation boundary | Typical start | Guests | GPU or passthrough | Kubernetes path | Main limitation |
|---|---|---|---|---|---|---|
| Container (runc) | Shared host kernel | Milliseconds | Linux processes | Yes | Native | Kernel exploit reaches the host |
| gVisor | User-space kernel and seccomp | Milliseconds to ~100 ms | Linux processes | Limited GPU support | RuntimeClass (runsc) | Syscall compatibility and I/O overhead |
| Firecracker | KVM and minimal VMM | ~125 ms boot, tens of ms from snapshot (vendor or single-machine figures) | Linux | No | Kata, partial | No devices beyond the basics; platform must be built around it |
| Cloud Hypervisor | KVM and modern VMM | ~200 ms (vendor figure) | Linux, Windows | Yes (VFIO) | Kata | Larger device model than Firecracker |
| QEMU microvm | KVM and large VMM | Slower than Firecracker | Most | Yes | Kata (most mature) | Largest attack surface |
| libkrun | KVM or Hypervisor.framework | Sub-second (self-reported) | Linux | macOS GPU via Venus | crun / Podman | Single-workload design, less production history |
| Kata Containers | VM per pod, choice of VMM | ~200 ms per pod (vendor figure) | Linux | Depends on VMM | Native via RuntimeClass | Node needs KVM; some Kubernetes features differ |
| Managed sandbox (E2B, Vercel, Lambda MicroVMs) | Provider's microVM | Sub-second from snapshot (vendor claim) | Linux | Mostly no | Not applicable | Data leaves the firm; isolation claims are self-reported |

## 10. Worked capital markets scenarios

- **An agent that analyses filings and earnings call transcripts by writing code.**
  - A research assistant agent writes Python to parse 10-K filings and compute ratios, and that code runs without human review.
  - A microVM is a good fit because the code is untrusted by construction, the runs are short, and a snapshot with pandas and parsing libraries preloaded keeps start-up low.
  - The sandbox should block internet egress except for an allow-list, because filings drafts or internal research could otherwise be sent out by a prompt-injected instruction, and the VM boundary does not prevent that.
- **Client-submitted strategies on a backtesting platform.**
  - A broker offers institutional clients a platform where they upload their own strategy code to backtest against the firm's historical tick data.
  - A microVM per run fits well, because each client's code must not read another client's strategy or results, and a shared-kernel container would leave a kernel exploit as a path between clients.
  - Firecracker's per-VM I/O rate limits help keep one client's heavy job from starving the others on the same host.
- **Third-party analytics on a shared Kubernetes platform.**
  - A bank runs vendor-supplied containers for trade surveillance and client mandate checks next to its own services.
  - Kata Containers under a separate RuntimeClass fits, because it isolates the vendor code without changing the vendor's images or the bank's deployment tooling.
  - If the vendor code processes material non-public information and the bank needs assurance that even the platform operators cannot read it, Kata with Confidential Containers on SEV-SNP or TDX hardware is the relevant option, at the cost of more complex attestation and key management.
- **Settlement break investigation by a coding agent.**
  - An operations team uses an agent that queries reconciliation data and writes scripts to classify settlement breaks.
  - A microVM fits for the script execution, but the larger risk is the agent's database credentials, so the sandbox should receive short-lived, read-only, scoped credentials through a gateway rather than standing credentials inside the VM.
- **Low-latency market data and order routing, where a microVM does not fit.**
  - A market-making system that reacts to exchange feeds in microseconds needs kernel-bypass networking, pinned cores and predictable latency.
  - A microVM adds a virtualised network path and scheduling jitter, and it gives no benefit because the code is the firm's own trusted code.
  - Such systems should run on bare metal or tuned hosts, with isolation handled by host separation and network segmentation.
- **A long-running internal risk engine, where a microVM adds little.**
  - An end-of-day value-at-risk engine is written and reviewed by the firm, runs for hours and needs large memory and possibly GPUs.
  - A container or a conventional VM is simpler, because there is no untrusted code to contain and the start-up advantage of a microVM does not matter for a long batch job.

## 11. Selection risks and checklist

- **Confirm that KVM is available.**
  - Firecracker, Cloud Hypervisor and Kata need `/dev/kvm`, which most cloud VMs do not expose unless the instance type supports nested virtualisation, so the hosting choice may force bare-metal instances.
  - gVisor with Systrap is the fallback where KVM is unavailable.
- **Treat the VM as one control among several.**
  - Network egress allow-lists, read-only or scoped credentials, filesystem limits, CPU and memory quotas, and maximum run time are needed in addition to the VM boundary.
- **Plan for snapshot hygiene.**
  - The guest must reseed randomness, refresh clocks and regenerate any secrets after a restore, and the platform should never bake long-lived credentials into a snapshot.
- **Measure with the actual workload.**
  - Published boot times and overhead figures conflict and are mostly vendor-reported, so the start-up time and throughput of the real workload should be measured on the real hosts.
- **Keep the VMM and guest kernel patched.**
  - MicroVM monitors have had CVEs, and the guest kernel image is now a component the platform team owns and must update.
- **Decide between building and buying.**
  - Self-hosting Firecracker means building networking, image distribution, snapshot storage, scheduling and monitoring, while a managed service moves that work to a vendor and moves the data outside the firm unless the vendor deploys into the firm's own cloud account.
- **Check data residency and audit requirements for managed services.**
  - Regulated firms should confirm where sandboxes run, what is logged, how long data is retained and whether the provider's isolation claims have independent assessment.

## Resources

- [Firecracker: Lightweight Virtualization for Serverless Applications (NSDI 2020)](https://www.usenix.org/conference/nsdi20/presentation/agache) is the original paper describing Firecracker's design and its use in Lambda.
- [Firecracker documentation and design notes](https://github.com/firecracker-microvm/firecracker/tree/main/docs) cover the API, the jailer, snapshots and production host setup.
- [Marc Brooker, "Seven Years of Firecracker"](https://brooker.co.za/blog/2025/09/18/firecracker) describes how AWS uses Firecracker for AgentCore and Aurora DSQL.
- [Cloud Hypervisor documentation](https://github.com/cloud-hypervisor/cloud-hypervisor/tree/main/docs) covers its device support, hotplug and TDX.
- [Kata Containers hypervisor comparison](https://github.com/kata-containers/kata-containers/blob/main/docs/hypervisors.md) lists which features each supported VMM provides.
- [gVisor architecture and performance guide](https://gvisor.dev/docs/architecture_guide/performance/) explains the main alternative to microVMs and its overheads.
- [Blending Containers and Virtual Machines (VEE 2020)](https://pages.cs.wisc.edu/~swift/papers/vee20-isolation.pdf) is a peer-reviewed comparison of gVisor, Firecracker and containers.
- [Fly.io, Firecracker vs gVisor](https://fly.io/learn/firecracker-vs-gvisor/) and [Northflank, how to sandbox AI agents](https://northflank.com/blog/how-to-sandbox-ai-agents) are vendor guides to agent sandboxing, useful for orientation but written by parties that sell the products.
- [AI Code Sandboxes: A Comparative Security Study, Part 1 (arXiv 2606.08433)](https://arxiv.org/abs/2606.08433) compares sandbox engines on attack surface, CVE history and patch cadence.
