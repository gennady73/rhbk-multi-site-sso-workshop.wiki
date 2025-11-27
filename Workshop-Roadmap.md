# **RHBK Multi-Site SSO Workshop: Project Roadmap**

This roadmap outlines the evolution of the "RHBK Multi-Site SSO Workshop," structured into distinct phases of modernization. Each milestone introduces a new layer of enterprise functionality, moving from a manual VM-based lab (V1) to a fully cloud-native, high-availability architecture (V3).

## **I. Phase 1: Foundational Baseline & Validation (V1)**

This phase ensures the core, VM-based multi-site architecture is functional, secure, and fully validated.

| Milestone | Status | Focus & Key Technical Goals |
| :---- | :---- | :---- |
| **[Milestone 1](https://github.com/gennady73/rhbk-multi-site-sso-workshop/milestone/1)** | **Completed** | **Foundational Architecture** (Current main branch baseline). Initial manual setup, RHBK clustering, and network configuration. Includes the established **Automated PKI** and the initial "Smart DNS" GSLB simulation. |
| **[Milestone 2](https://github.com/gennady73/rhbk-multi-site-sso-workshop/milestone/4)** | **(Next Up)** | **Core Lab Validation (V1 Final)**. The goal is to finish the core V1 workshop. **Test Application:** Deploy test applications and configure RHBK Clients (via Admin CLI). **Validation:** Execute full multi-site session failover and cross-site replication tests to confirm the entire architecture is production-ready. |

## **II. Phase 2: Enterprise Automation (V2)**

This phase modernizes the delivery process by transitioning to Infrastructure as Code (IaC) and upgrading the caching layer to a commercial Red Hat product.

| Milestone | Focus | Key Technical Goals |
| :---- | :---- | :---- |
| **[Milestone 3](https://github.com/gennady73/rhbk-multi-site-sso-workshop/milestone/5)** | **Enterprise Automation (Ansible)** | **IaC:** Replace all custom shell scripts (distribute-certificates.sh, etc.) with idempotent **Ansible Playbooks** for secure, repeatable configuration and deployment management. **Data Grid Upgrade:** Replace the built-in/community Infinispan with a dedicated, external **Red Hat Data Grid (RHDG)** cluster, leveraging Path B. |

## **III. Phase 3: Cloud-Native Migration (V3)**

This phase migrates the entire environment to the OpenShift control plane, showcasing a true hybrid/cloud-native solution.

| Milestone | Focus | Key Technical Goals |
| :---- | :---- | :---- |
| **[Milestone 4](https://github.com/gennady73/rhbk-multi-site-sso-workshop/milestone/6)** | **Cloud-Native Migration** | **Platform Shift:** Migrate RHBK and RHDG deployments to two separate **OpenShift Clusters**. **Clustering:** Implement Kubernetes-native cluster discovery using the JGroups **KUBE\_PING** protocol, moving away from complex TCP/static configuration. **Management:** Utilize **Keycloak and Data Grid Operators** for lifecycle management. |
| **[Milestone 5](https://github.com/gennady73/rhbk-multi-site-sso-workshop/milestone/7)** | **Hybrid Infrastructure** | **Virtualization Integration:** Utilize **OpenShift Virtualization (KubeVirt)** to create and manage the remaining "Site Zero" components (Global HAProxy/BIND, Shared DB) as internal Virtual Machines (VMs) within the OpenShift control plane. **Goal:** Demonstrate the migration path for existing legacy VM infrastructure into a cloud environment. |
| **[Milestone 6](https://github.com/gennady73/rhbk-multi-site-sso-workshop/milestone/8)** | **Database Redundancy** | **Active-Active DB:** Replace the single, shared PostgreSQL database with a geographically distributed **Active-Active** database cluster (e.g., **MariaDB Galera Cluster**). **Zero RPO:** Configure synchronous replication across sites to eliminate data loss during failover.  ![Image of MariaDB Galera Cluster Architecture][image1] Shutterstock |
