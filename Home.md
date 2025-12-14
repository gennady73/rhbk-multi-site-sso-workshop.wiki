# **RHBK Multi-Site SSO Workshop**

This workshop provides a comprehensive, hands-on guide for deploying a Proof of Concept (POC), highly available (HA) **Red Hat Build of Keycloak (RHBK) Multi-Site Cluster**.

- This workshop is built as a direct continuation and modernization effort of the previous Keycloak demonstration repository: [Keycloak 7.6.x Demo](https://github.com/gennady73/keycloak-demo)

- The current project evolves the architecture to RHBK v26.2.x, in attempt to move beyond simple single-node deployments and demonstrate solutions for deployment of Single-Sign-On (SSO) service across distributed data-centers(sites).

⚠️  

```
DISCLAIMER: Community Proof of Concept (POC)

This workshop guide is a work-in-progress and is intended strictly for 
educational and experimental purposes.   
It is NOT a supported Red Hat product or official reference architecture.    
DO NOT deploy this configuration into a Production environment.    
All scripts and configurations are provided "as-is" for demonstration only. 
For production-grade support, please consult official Red Hat documentation and support channels.
```


## **Getting Started**

The lab is structured into sequential chapters. Start with the **README** for prerequisites and the initial setup.

* **View Workshop Instructions:** The full step-by-step lab guide is in the repository's [**README.md**](https://github.com/gennady73/rhbk-multi-site-sso-workshop/blob/main/README.md).  
* **Project Roadmap:** See the long-term plan, including Ansible and OpenShift migrations, on the [**Workshop Roadmap**](https://github.com/gennady73/rhbk-multi-site-sso-workshop/wiki/Workshop-Roadmap) page.  
* **Lab Topology:** Find the full list of required VMs and IP addresses for both Path A and Path B on the [**Lab Topology**](https://github.com/gennady73/rhbk-multi-site-sso-workshop/blob/main/01-Introduction/lab-topology.md) page.

## **Core Architecture: Key Concepts**

The architecture relies on several advanced concepts to achieve global high availability and zero downtime.

| Concept | Description | Status in V1 (Milestone 1\) |
| :---- | :---- | :---- |
| **Multi-Site Deployment** | Three distinct sites (Site A, Site B, Site C), each running its own RHBK cluster and local load balancer. | **Implemented** |
| **Cross-Site Cache Replication** | Uses Infinispan (or RHDG in future versions) **RELAY2** to ensure session and token data is replicated instantly between all sites. | **Implemented** |
| **Active-Active Security** | A custom, automated PKI (Certificate Authority) setup ensures end-to-end TLS trust for all internal services (RHBK, HAProxy, Prometheus). | **Implemented** |
| **GSLB Failover** | Simulation of Global Load Balancing to route users to the nearest *healthy* site. | **Implemented (Initial "Smart DNS" Architecture)** |

## **Project Evolution and Milestones**

This project is planned across several milestones, focused on continuous modernization:

| Phase | Goal | Key Technologies |
| :---- | :---- | :---- |
| **Phase 1 (V1)** | **Baseline Functional Lab** | Manual VM Setup, Custom PKI, **Infinispan**, "Smart DNS" GSLB. |
| **Phase 2 (V2)** | **Enterprise Automation** | **Ansible** Playbooks, **Red Hat Data Grid (RHDG)** Caching. |
| **Phase 3 (V3)** | **Cloud-Native Hybrid** | **OpenShift**, **KubeVirt**, **MariaDB Galera (Active-Active)**. |

For a detailed breakdown of each milestone, please see the [**Workshop Roadmap**](https://github.com/gennady73/rhbk-multi-site-sso-workshop/wiki/Workshop-Roadmap.md) page.