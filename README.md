<!--
SPDX-FileCopyrightText: 2024 - 2026 University of Manchester

SPDX-License-Identifier: apache-2.0
-->

# pip-compile action
pip-compile action is a GitHub Action adapted from the original `pip-tools-actions` repository.

The original project provides GitHub Actions for pip-tools and is open for public use. 

`pip-compile action` uses pip-compile to manage Python project dependencies and their versions. It takes pyproject.toml or requirements.in as input and generates a requirements.txt file with pinned dependency versions.

# Warning
This code is in development - until this is finished we do not recommend you use this tool to manage your requirements files.

## Python, pip, and pip-tools compatibility

Before installing the requested pip and pip-tools versions, the action checks them
against the Python interpreter available on `PATH`. It uses pip's resolver and
package metadata for this check. If compatibility cannot be verified, the action
fails before installation.

Set up the Python version in the calling workflow before using this action. The
action detects that interpreter automatically; it does not take a separate
Python-version input. The check validates declared package constraints, not a
project-maintained list of tested combinations.

An empty value or `latest` for either `pip-version` or `pip-tools-version` is
resolved from the configured package index at run time, so the selected versions
may change over time.

# Credits
This project is based on the original [pip-tools-actions](https://github.com/UW-GAC/pip-tools-actions) repository. We acknowledge and thank the original project for providing the foundation for this adapted tool.
