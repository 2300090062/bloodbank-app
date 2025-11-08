# BloodBank-App (ready-to-deploy)

This repository contains a ready-to-upload skeleton for deploying the Blood Banking Fullstack Application
to Kubernetes using **Helm** and **Ingress**. It includes:

- Frontend and Backend sample Dockerfiles
- Helm chart (`charts/bloodbank`) with templates (Deployment, Service, Ingress, HPA, PDB)
- `values.yaml` with example values
- GitHub Actions workflow to build images and deploy with Helm

**Usage**
1. Replace placeholder image names/tags with your registry.
2. Add real application source into `frontend/` and `backend/`.
3. Commit and push to your GitHub, then configure secrets (DOCKER_USER, DOCKER_PASS, KUBECONFIG).
4. Run `helm upgrade --install bloodbank charts/bloodbank -n blood -f charts/bloodbank/values.yaml`