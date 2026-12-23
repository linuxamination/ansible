## Overview

This repository maintains idempotent Ansible playbooks, reusable roles, inventory layouts, and configuration baselines for Linux systems administration and DevOps automation.

## Directory Layout

```text
├── playbooks/              # Targeted Ansible playbooks (hardening, patching, proxies, monitoring, backups)
├── roles/                  # Modular Ansible roles with tasks, handlers, defaults, and templates
├── inventories/            # Environment inventories and group_vars (staging, production)
├── scripts/
│   ├── ansiblegen.py       # Generates Ansible artifacts from list.txt tasks via Gemini
│   └── next_task.py        # Appends a unique Ansible task to list.txt above the trailing comma
├── .github/workflows/
│   └── daily-commit.yml    # GitHub Actions workflow for generation, commit, and push
├── list.txt                # Pipe-delimited queue of target_path|Create <description> entries
└── ansible.cfg             # Baseline Ansible configuration
