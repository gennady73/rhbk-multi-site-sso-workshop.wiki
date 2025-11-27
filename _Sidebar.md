## **Workshop Structure (Learning Objectives)**

This workshop is divided into the following labs. It is recommended to proceed in order.

* 01 **[Introduction](../tree/main/01-Introduction/introduction.md)**

   - [Overview](../tree/main/01-Introduction/introduction.md#11-the-challenge-why-multi-site)
   - [Architecture](../tree/main/01-Introduction/introduction.md#13-workshop-architecture-overview)
   - [Choosing Your Caching Path (Path A vs. Path B)](../tree/main/01-Introduction/introduction.md#14-critical-concept-the-two-learning-paths-for-caching)
   - [Prerequisites](../tree/main/01-Introduction/introduction.md#15-workshop-prerequisites)

* 02 **[RHBK-Server-Setup](../tree/main/02-RHBK-Server-Setup/README.md)**

   - [Configuring a secure systemd service](../tree/main/02-RHBK-Server-Setup/01-service-management.md)    
   - [Hardening the build and maintenance lifecycle](../tree/main/02-RHBK-Server-Setup/02-build-and-maintenance.md)    
   - [Workshop Certificates Setup](../tree/main/02-RHBK-Server-Setup/03-certificate-setup.md)    
   - [Base server configuration (keycloak.conf)](../tree/main/02-RHBK-Server-Setup/04-core-configuration.md)    

* 03 **[Multi-Site-Replication](../tree/main/03-Multi-Site-Replication/README.md)**

   - [Implementing the "Split Path" caching configuration](../tree/main/03-Multi-Site-Replication/README.md#the-two-learning-paths-for-caching)
   - Path A:
      - [Native RHBK Multi-Site (Embedded Cache)](../tree/main/03-Multi-Site-Replication/01-rhbk-ispn-int-deployment.md)    
   - Path B:
      - [RHBK Multi-Site (Remote Cache)](../tree/main/03-Multi-Site-Replication/02-rhbk-ispn-ext-deployment.md)    
      - [External Infinispan Cross-Site (Remote Cache)](../tree/main/03-Multi-Site-Replication/03-ispn-ext-deployment.md)    
   - [Firewall configurations](../tree/main/03-Multi-Site-Replication/04-firewall.md)

* 04 **[Site-LoadBalancers](../tree/main/04-Site-Local-Load-Balancers/README.md)**

   - [Configuring site-local HAProxy instances](../tree/main/04-Site-Local-Load-Balancers/01-site-local-HAProxy-configuration.md)
   * TLS Termination and Forwarded headers
   - [Session affinity (stickiness) using KC_SESSION](../tree/main/04-Site-Local-Load-Balancers/01-site-local-HAProxy-configuration.md#step-5-create-the-haproxy-configuration)    

* 05 **[GSLB-Simulation](../tree/main/05-GSLB-Simulation/README.md)**

   - [Simulating a Global Server Load Balancer (GSLB)](../tree/main/05-GSLB-Simulation/README.md)
   - [Configuring BIND as an authoritative DNS server](../tree/main/05-GSLB-Simulation/bind-setup.md)    
   - [Configuring the global HAProxy entrypoint](../tree/main/05-GSLB-Simulation/global-haproxy.md)    
   - [Implementing the gslb_check.sh health check script](../tree/main/05-GSLB-Simulation/health-check-script.md)    

* 06 **[Observability-Stack](../tree/main/06-Observability-Stack/README.md)**
   - [Deploying the stack (Prometheus, Grafana, Splunk) via docker-compose](../tree/main/06-Observability-Stack/01-deployment.md)    
   - [Configuring Prometheus to scrape RHBK metrics](../tree/main/06-Observability-Stack/02-prometheus-config.md)    
   - [Integrating Splunk for log aggregation](../tree/main/06-Observability-Stack/03-splunk-config.md)    
   - [Configuring Alertmanager](../tree/main/06-Observability-Stack/04-alertmanager-config.md)
   - [Importing and analyzing Grafana dashboards](../tree/main/06-Observability-Stack/05-grafana-setup.md)    
