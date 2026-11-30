---
title: "Week 11"
parent: Schedule
nav_order: 11
---

# Week 11 - Ansible Fundamentals
{: .no_toc }

---

## Topics

- Control nodes and managed nodes; checking the Ansible installation and configuration
- Inventories, host groups, connectivity checks, and target selection
- YAML indentation and playbook syntax: plays, tasks, modules, and privilege escalation
- Worked examples with `become`, `loop`, `when`, and `delegate_to`
- Package, service, and file modules; variables, gathered facts, `register`, `set_fact`, and `debug`
- Jinja2 templates, handlers, and secret management with Ansible Vault and `no_log`
- Syntax checks, check mode, second runs, and interpreting `ok`, `changed`, and `failed`
- Roles as a way to organize related tasks for reuse

## Supplemental Readings & Videos

### Readings

- [Working with Ansible playbooks](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks.html) — Covers reusable playbooks, organizing automation, and practices for maintainable configuration.
- [Ansible getting started](https://docs.ansible.com/ansible/latest/getting_started/index.html) — Introduces inventory, ad hoc commands, and a first playbook.
- [Playbook guide](https://docs.ansible.com/projects/ansible/latest/playbook_guide/index.html) — Includes loops, conditionals, delegation, templating, and privilege escalation.
- [Ansible Vault](https://docs.ansible.com/projects/ansible/latest/vault_guide/vault.html) — Explains encrypted variables and files, including the limits of encryption during a run.

### Videos

- [AnsibleFest 2025 keynote: enterprise automation](https://www.youtube.com/watch?v=OiQDFjmWGUc) — Ansible's conference keynote discusses how enterprise automation supports resilience, compliance, and security.

---
## Slides

[Ansible Fundamentals]({{ site.baseurl }}/lectures/CYBER444_Week11_Ansible_Fundamentals.pptx)

---


## Homework

| Track | Assignment |
|---|---|
| **Both Tracks** | [HW 11 - Ansible Hardening Change Review]({% link homework/hw-11.md %}) |

---

[← Previous Week]({{ site.baseurl }}/schedule/week-10/)&nbsp;&nbsp;&nbsp;[Next Week →]({{ site.baseurl }}/schedule/week-12/)
{: .text-right }
