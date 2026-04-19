# Kubernetes Multi-Cluster & Multi-Cloud E-Commerce System with Consul

## Project Overview
This repository contains the source code and configuration files to deploy a highly available, multi-cloud e-commerce system across AWS EKS (Amazon Web Services Elastic Kubernetes Service) and Linode LKE (Linode Kubernetes Engine). By utilizing HashiCorp Consul as a Service Mesh, this project demonstrates Cluster Peering, secure mTLS communication, and automated failover between cloud providers.

## Repository Structure

1. `microservices-demo/`: The application source code for the 11-tier microservices e-commerce application, deployed using publicly available GCP images as per assignment instructions.
2. `consul-crash-course/`: The Infrastructure as Code (Terraform) and Kubernetes manifests used to provision the clusters, install Consul, and configure cross-cloud failover.

## Architecture

- **Primary Cloud:** Linode LKE — runs the full e-commerce application stack
- **Secondary Cloud:** AWS EKS — runs the backup shipping service for failover demonstration
- **Service Mesh:** HashiCorp Consul — handles cluster peering, mTLS encryption, and automatic traffic failover

## Deployment Steps

1. Provision AWS EKS cluster using Terraform
2. Provision Linode LKE cluster manually via Linode Dashboard
3. Install Consul on both clusters via Helm
4. Configure Consul Cluster Peering between eks and lke datacenters
5. Deploy e-commerce application to Linode LKE
6. Deploy backup shippingservice to AWS EKS
7. Apply exported-service.yaml and service-resolver.yaml for failover routing

## Credits and Acknowledgements

- **Application Source Code:** [GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo)
- **Terraform and Kubernetes Manifests:** [TechWorld with Nana](https://gitlab.com/twn-youtube/consul-crash-course)
