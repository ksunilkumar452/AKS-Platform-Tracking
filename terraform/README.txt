# AKS Enterprise Platform

This repo provisions an AKS cluster with Terraform, deploys a sample Helm app, and automates CI/CD with Azure DevOps.

## Steps
1. Deploy AKS:
   ```bash
   cd terraform/aks
   terraform init
   terraform apply
