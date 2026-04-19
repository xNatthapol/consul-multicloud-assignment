# Kubernetes Multi-Cluster & Multi-Cloud E-Commerce System with Consul

## 📌 Project Overview
This repository contains the source code and configuration files to deploy a highly available, multi-cloud e-commerce system across AWS EKS and Linode LKE. By utilizing HashiCorp Consul as a Service Mesh, this project demonstrates Cluster Peering, secure mTLS communication, and automated failover. 

## 📂 Repository Structure
1. `microservices-demo/`: The application source code for the 11-tier microservices e-commerce application. (Deployed using publicly available GCP images as per assignment instructions).
2. `consul-crash-course/`: The Infrastructure as Code (Terraform) and Kubernetes manifests used to provision the clusters, install Consul, and configure failover.

## 🏆 Credits & Acknowledgements
- **Application Source Code:** [GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo)
- **Terraform & Kubernetes Manifests:** [TechWorld with Nana](https://gitlab.com/twn-youtube/consul-crash-course)
