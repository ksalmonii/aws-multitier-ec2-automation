# Multi-Tier Automated EC2 Infrastructure via Terraform

## 🏗️ Project Overview
This Infrastructure as Code (IaC) repository provisions an automated, decoupled web architecture within AWS using Terraform. The deployment models a classic multi-tier application pipeline consisting of a public-facing Web Server bootstrapped automatically with a bash utility, an isolated back-end Database Node, an Elastic IP for static public routing, and an optimized, programmatic firewall configuration using dynamic logic blocks.

---

## 🗺️ Architectural Diagram

```text
       [ THE GLOBAL INTERNET ]
                 │
                 ▼  (Ports 80 / 443)
       ┌────────────────────────┐
       │   AWS Elastic IP (EIP) │
       └────────────────────────┘
                 │
                 ▼
 ┌────────────────────────────────────────────────────────┐
 │                      AWS VPC                           │
 │                                                        │
 │  ┌──────────────────────────────────────────────────┐  │
 │  │    Stateful Security Group Firewall              │  │
 │  │    (Dynamic Ingress/Egress Loops: 80, 443)       │  │
 │  └───────────────────────┬──────────────────────────┘  │
 │                          │                             │
 │                          ▼                             │
 │             ┌─────────────────────────┐                │
 │             │   Web Server Instance   │                │
 │             │      (t2.micro)         │                │
 │             ├─────────────────────────┤                │
 │             │  Bootstraps App via:    │                │
 │             │   `server-script.sh`    │                │
 │             └─────────────────────────┘                │
 │                          │                             │
 │                          ▼ (Internal VPC Route)        │
 │             ┌─────────────────────────┐                │
 │             │  Database Server Node   │                │
 │             │      (t2.micro)         │                │
 │             ├─────────────────────────┤                │
 │             │  Isolated Private IP    │                │
 │             └─────────────────────────┘                │
 └────────────────────────────────────────────────────────┘