# Kubernetes Bootcamp Project

This repository contains Kubernetes manifests for a full-stack application deployment using ArgoCD.

## Project Structure

```
.
├── applications/          # Application deployments and services
│   ├── backend.yaml       # Backend deployment and configuration
│   ├── frontend.yaml      # Frontend deployment and configuration
│   ├── service-backend.yaml    # Backend service
│   ├── service-frontend.yaml   # Frontend service
│   └── configmap.yaml     # Application configuration
├── infrastructure/        # Infrastructure components
│   ├── metallb.yaml       # MetalLB load balancer configuration
│   ├── gateway.yaml       # Gateway API configuration
│   ├── gatewayclass.yaml  # Gateway class definition
│   ├── routes.yaml        # HTTP routing rules
│   ├── http-redirect.yaml # HTTP to HTTPS redirect
│   ├── certificate.yaml   # TLS certificates
│   ├── clusterissuer.yaml # cert-manager cluster issuer
│   ├── cloudflare.yaml    # Cloudflare DNS configuration
│   ├── referencegrant.yaml # Gateway API reference grants
│   ├── secrets.yaml       # Application secrets
│   └── Namespace.yaml     # Namespace definitions
├── argocd/               # ArgoCD configurations and applications
│   ├── argocd-certificate.yaml     # ArgoCD certificate
│   ├── argocd-app-backend.yaml     # ArgoCD backend application
│   ├── argocd-app-frontend.yaml    # ArgoCD frontend application
│   ├── argocd-app-infrastructure.yaml # ArgoCD infrastructure application
│   └── argocd-app-certificate.yaml # ArgoCD certificate application
├── database/             # Database configurations
│   └── [database files]
├── scripts/              # Utility scripts
│   └── get-docker.sh     # Docker installation script
└── README.md             # This file
```

## ArgoCD Applications

This project uses ArgoCD for GitOps deployment with the following applications:

- **backend**: Deploys the backend application
- **frontend**: Deploys the frontend application
- **infrastructure**: Deploys all infrastructure components (gateway, services, secrets, etc.)
- **argocd-certificate**: Manages the ArgoCD TLS certificate

## Deployment

1. Ensure ArgoCD is installed and running
2. Apply the ArgoCD applications:
   ```bash
   kubectl apply -f argocd/
   ```
3. Monitor deployment status in the ArgoCD UI

## Components

- **Backend**: Node.js/Express application with Prisma ORM
- **Frontend**: React application
- **Database**: PostgreSQL database
- **Infrastructure**: Gateway API, MetalLB, cert-manager, Cloudflare DNS</content>
<parameter name="filePath">/home/ubuntu/devops-projects/README.md