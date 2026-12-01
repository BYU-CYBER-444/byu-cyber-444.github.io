---
title: "Week 14"
parent: Schedule
nav_order: 14
---

# Week 14 - Container Security & AI Infrastructure
{: .no_toc }

---

## Topics

- Containers and Docker: images, layers, registries, namespaces, cgroups; essential Docker commands; volumes and networking; Docker Compose
- Hypervisor security: Type 1 vs. Type 2 hardening, VM isolation, CIS VMware/Hyper-V benchmarks
- Docker security model: namespaces, cgroups, capabilities; CIS Docker Benchmark
- Kubernetes security basics: RBAC, Network Policies, Pod Security Standards
- Container image scanning with Trivy; runtime threat detection with Falco
- AI infrastructure hardware: GPU servers (NVIDIA A100/H100, PCIe vs. NVLink), CUDA driver management
- AI model serving: Ollama, vLLM, Text Generation Inference (TGI)
- Resource quotas and isolation for AI workloads (systemd cgroups, NVIDIA MIG)
- Securing AI systems: model access control, data pipeline security, preventing model exfiltration
- AI governance: acceptable use policies, data retention, audit logging for model queries

## Supplemental Readings & Videos

### Readings

- [NIST SP 800-190: Application Container Security Guide](https://csrc.nist.gov/pubs/sp/800/190/final) — NIST guidance on container risks and safeguards across images, runtimes, registries, and hosts.
- [NVIDIA Multi-Instance GPU User Guide](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/) — Explains GPU partitioning and workload isolation relevant to shared AI infrastructure.

### Videos

- [Container Security and Docker Scout](https://www.docker.com/resources/container-security-and-docker-scout-on-demand-training/) — Docker training covers container users, privileges, images, vulnerabilities, and remediation.

---
## Slides

[Container & Hypervisor Security]({{ site.baseurl }}/lectures/CYBER444_Week14_Container_and_Hypervisor_Security.pptx)

[AI Infrastructure & Security]({{ site.baseurl }}/lectures/CYBER444_Week14_AI_Infrastructure_and_Security.pptx)

---

## Labs

| Track | Lab |
|---|---|
| **Cyber Track** | [CYBER LAB 14 - Docker & Container Security Hardening]({% link labs/cyber-lab-14.md %}) |
| **IT Track** | [IT LAB 14 - AI Inference Server Setup and Governance]({% link labs/it-lab-14/index.md %}) |


---

## Homework

| Track | Assignment |
|---|---|
| **Cyber Track** | [CYBER HW 14 - Container Security Audit & Hardened Deployment]({% link homework/cyber-hw-14.md %}) |
| **IT Track** | [IT HW 14 - On-Premises AI Inference Server Proposal]({% link homework/it-hw-14.md %}) |

---

[← Previous Week]({{ site.baseurl }}/schedule/week-12/)&nbsp;&nbsp;&nbsp;[Next Week →]({{ site.baseurl }}/schedule/week-15/)
{: .text-right }
