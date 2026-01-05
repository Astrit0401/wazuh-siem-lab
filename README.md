# Wazuh SIEM Lab

This is a home project where I have set up a SIEM environment with Wazuh on Ubuntu.

## Architecture

- Wazuh Manager + Indexer + Dashboard on Ubuntu Server (192.168.0.167)
- One or more Ubuntu agents with Wazuh Agent installed
- VirtualBox with bridged network so that all VMs are on the same subnet

## Features

- System and security log collection
- File Integrity Monitoring (FIM)
- Monitoring sudo errors, auth attempts and system changes
- Dashboards and searches in Wazuh

## Technology

- Ubuntu Server
- Wazuh 4.14
- VirtualBox
- systemd, journalctl, bash
