
# Disk Usage Report Automation with Ansible

This Ansible project collects disk usage statistics from PROD and NONPROD servers, generates an HTML report, and sends it via email.

## Features

- Dynamically selects paths based on hostname
- Collects disk usage using `df -h`
- Aggregates results for PROD and NONPROD groups
- Generates a color-coded HTML report
- Sends the report via email with attachment

## Requirements

