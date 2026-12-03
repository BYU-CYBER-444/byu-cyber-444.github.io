---
title: "Part 1 - Ollama Deployment and Model Management"
parent: "IT LAB 14 - AI Inference Server Setup and Governance"
grand_parent: Labs
nav_order: 1
---

# Part 1 - Ollama Deployment and Model Management
{: .no_toc }

<details open markdown="block">
  <summary>Contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

---

**Optional background — watch before starting:**

<iframe width="100%" style="aspect-ratio:16/9;border:0;border-radius:6px" src="https://www.youtube.com/embed/WxYC9-hBM_g" title="Run your own AI (but private) - NetworkChuck" allowfullscreen></iframe>

NetworkChuck (~25 min) — Ollama installation and running local models on a self-hosted server. Close to what this part covers.

## Install Prerequisites

Rocky Linux 9 does not include pip by default. Use `dnf` to install Python 3, pip, and `jq`. Then use `pip3` to install the `requests` Python package.

## Install Ollama

Install Ollama using the official one-line installer from ollama.ai:

```bash
curl -fsSL https://ollama.ai/install.sh | sh
```

## Pull Models

Pull the following three models from Hugging Face using `ollama pull`. Ollama supports pulling GGUF models directly from HuggingFace using the `hf.co/` prefix. Pulling all three will take several minutes depending on your connection speed.

- `hf.co/bartowski/Llama-3.2-1B-Instruct-GGUF:Q4_K_M` - small model (~0.8 GB), fast on CPU
- `hf.co/bartowski/Llama-3.2-3B-Instruct-GGUF:Q4_K_M` - medium model (~2.0 GB)
- `hf.co/bartowski/Mistral-7B-Instruct-v0.3-GGUF:Q4_K_M` - larger quantized model (~4.1 GB)

## Configure Ollama for Production Use

Create the directory `/etc/systemd/system/ollama.service.d/` and write an `override.conf` file inside it. The file must configure the following environment variables with these exact values (the grader checks them):

{: .tip }
> **What is a systemd drop-in?** The drop-in directory holds files that *merge with* the base unit - they do not replace it. Any `[Service]` entries in `override.conf` are layered on top of the installer's unit. Run `systemctl daemon-reload` after any change; systemd reads all unit files at that point and does not detect changes automatically.

The directory structure looks like this:

```
/etc/systemd/system/
├── ollama.service          ← base unit (created by installer - do not edit)
└── ollama.service.d/       ← the directory you create
    └── override.conf       ← your additions
```

```mermaid
graph LR
    base["ollama.service\n(base unit)"]
    override["override.conf\n(your file)"]
    runtime["Running service\n(merged result)"]

    base -->|"loaded by systemd"| runtime
    override -->|"merged on top"| runtime
```

| Variable | Required value | Purpose |
|---|---|---|
| `OLLAMA_HOST` | `127.0.0.1:11434` | Bind to loopback only (Nginx handles external routing) |
| `OLLAMA_MAX_LOADED_MODELS` | `2` | Limit concurrent loaded models |
| `OLLAMA_NUM_PARALLEL` | `4` | Allow parallel inference threads |
| `OLLAMA_KEEP_ALIVE` | `5m` | Unload idle models after 5 minutes |
| `OLLAMA_MAX_QUEUE` | `10` | Maximum queued requests |

The file also needs `LimitNOFILE=65536` under `[Service]`. Example structure:

```ini
[Service]
Environment="VARIABLE_NAME=value"
# ... one line per variable
LimitNOFILE=65536
```

After saving the file, reload the systemd daemon and restart Ollama.

Ollama listens only on the loopback interface. Nginx (Part 3) handles all external traffic through port 8080, so port 11434 never needs to be opened in the firewall.

## Verification

You should see the three model names and `active` before capturing:

```bash
curl -s http://localhost:11434/api/tags | jq '.models[].name'
sudo systemctl is-active ollama
```

If any model is missing, re-run its `ollama pull hf.co/...` command. If the service is not
active, check `journalctl -u ollama -n 30` before proceeding.

## Part 1 Capture Commands

```bash
ollama list > ~/lab14-submission/part1_models.txt
systemctl is-active ollama > ~/lab14-submission/part1_service.txt
systemctl show ollama --property=Environment > ~/lab14-submission/part1_override.txt
```

---

{: .highlight }
> **Before moving on - Part 1 complete when:**
> - The Ollama service is running and shows `active` when you check its status
> - All three models appear when you list installed models
> - Checking the running service's environment shows the override variables you set
> - The three capture files exist in `~/lab14-submission/` and are not empty

---

[← Prev: Overview](index) · [Next: Part 2 →](part2)

[← Back to Labs]({{ site.baseurl }}/labs/)
