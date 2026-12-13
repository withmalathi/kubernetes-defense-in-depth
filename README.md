# Kubernetes Defense-in-Depth: A Practical DevSecOps Security Lab

## 1. Project Overview

Kubernetes provides orchestration for containerized applications, but running an application inside a Kubernetes cluster does not automatically make it secure.

A secure Kubernetes environment requires multiple layers of protection covering container images, software supply chains, workload identities, access permissions, network communication, secrets, runtime activity and infrastructure configuration.

This project demonstrates a practical, layered approach to Kubernetes security using open-source DevSecOps tools.

The lab uses **OWASP Juice Shop**, an intentionally vulnerable web application, as its application workload. Instead of building a simple demonstration container, the project uses a real e-commerce-style application with product listings, images, user authentication, shopping baskets and application APIs.

The application runs locally inside Minikube. The security configurations, implementation files, test procedures, scan reports and documentation are maintained in this GitHub project.

The objective is to understand not only how to configure security tools, but also why each security control is needed, how it works, how to test it and how to verify its effectiveness.

### Application Preview

The lab uses OWASP Juice Shop as its application workload.

![OWASP Juice Shop storefront](screenshots/10-juice-shop-storefront.png)

The application runs locally through Minikube and is accessed using Kubernetes port-forwarding.

## 2. Project Goals

The project aims to implement nine layers of Kubernetes and DevSecOps security.

| Layer | Security objective | Technology |
|---|---|---|
| 1. Container Image Security | Identify vulnerabilities in container images | Trivy |
| 2. Image Signing | Establish image authenticity and integrity | Cosign |
| 3. Admission Control | Enforce deployment security policies | Kyverno |
| 4. Access Control | Apply least-privilege permissions | Kubernetes RBAC |
| 5. Network Security | Restrict unnecessary pod-to-pod communication | Kubernetes NetworkPolicy |
| 6. Service-to-Service Security | Secure service communication using mutual TLS | Istio |
| 7. Secrets Management | Store and manage application secrets securely | HashiCorp Vault |
| 8. Runtime Security | Detect suspicious container activity | Falco |
| 9. Node Security | Audit Kubernetes security configurations and node settings | kube-bench and Ansible |

### CI/CD and Automation

Tekton Pipelines will be used as the Kubernetes-native CI/CD execution engine.

The intended workflow is:

- **GitHub:** Source code and configuration management.
- **Tekton:** Pipeline execution and automation.
- **Trivy:** Image vulnerability scanning.
- **Cosign:** Image signing and verification.
- **Kyverno:** Admission policy enforcement.

Additional Tekton components may be introduced as the project develops.

## 3. Application Used in the Lab

### OWASP Juice Shop

This project uses [OWASP Juice Shop](https://github.com/juice-shop/juice-shop), an intentionally vulnerable open-source web application developed by the OWASP Juice Shop contributors.

Juice Shop provides a realistic application workload for demonstrating container security and Kubernetes security controls.

The application includes:

- Product catalogue and product images.
- User registration and login.
- Shopping basket functionality.
- Application APIs.
- A browser-based web interface.

**Why Juice Shop?**

A real application makes it possible to demonstrate how Kubernetes security controls protect workloads that provide actual application functionality.

The application is intentionally vulnerable. The purpose of this project is to demonstrate platform, container, deployment and supply-chain security controls. These controls do not automatically fix vulnerabilities in the application's source code or business logic.

**Application attribution**

- Original application: https://github.com/juice-shop/juice-shop
- Original project license: MIT License
- Application source and ownership remain with the original contributors.

The Kubernetes configurations, security implementations, pipelines, testing procedures and documentation developed for this lab are the practical implementation work of this project.

### Local-only application policy

Juice Shop is intentionally vulnerable and must remain restricted to the local learning environment.

- Do not expose it through a public Ingress.
- Do not create a public LoadBalancer for it.
- Do not configure router port forwarding.
- Do not publish a publicly accessible vulnerable application endpoint.
- Keep the GitHub repository focused on source files, manifests, documentation and test evidence.

## 4. Architecture and Environment

### Local lab architecture

The current environment uses WSL2, Ubuntu, Docker and Minikube.

```text
Developer Workstation
        |
        |
   WSL2 Ubuntu 24.04
        |
        |
       Docker
        |
        |
      Minikube
   Kubernetes v1.37
        |
        |
   juice-shop namespace
        |
        +-----------------------+
        |                       |
   Juice Shop Pod         ClusterIP Service
        |                       |
        +-----------------------+
                    |
              Local port-forward
                    |
                 Browser
             localhost:3001
```

The browser accesses the application through a local port-forward. The Service remains a ClusterIP service inside Kubernetes.

### Verified environment

Environment information recorded during the initial project setup:

| Component | Version / Configuration |
|---|---|
| Operating System | Ubuntu 24.04 |
| Environment | WSL2 |
| Docker | 29.10.1 |
| kubectl | v1.37.0 |
| Minikube | v1.39.0 |
| Kubernetes | v1.37.0 |
| Container Runtime | containerd 2.3.4 |
| Git | 2.43.0 |
| Trivy | v0.77.0 |
| CPU | 4 cores |
| Available memory at initial inspection | Approximately 3.2 GiB |

The available memory is an observation from the lab setup, not a fixed requirement.

### Check the environment

Check the installed versions:

```bash
docker --version
kubectl version --client
minikube version
git --version
trivy --version
```

Check Minikube:

```bash
minikube status
```

Check the current Kubernetes context:

```bash
kubectl config current-context
```

Expected context:

```text
minikube
```

Check the cluster nodes:

```bash
kubectl get nodes -o wide
```

![Minikube node status](screenshots/3-kubectl-get-nodes.png)

Check cluster resources:

```bash
kubectl top nodes
```

## 5. Repository Structure

```text
kubernetes-defense-in-depth/
│
├── README.md
├── .gitignore
│
├── architecture/
│
├── application/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── juice-shop-deployment.yaml
│   └── juice-shop-service.yaml
│
├── image-security/
│   └── trivy/
│
├── image-signing/
│   └── cosign/
│
├── admission-control/
│   └── kyverno/
│
├── rbac/
│
├── network-security/
│
├── service-mesh/
│
├── secrets-management/
│
├── runtime-security/
│
├── node-hardening/
│
├── ci-cd/
│   └── tekton/
│
├── reports/
│   └── juice-shop-original.json
│
└── screenshots/
```

Directories will contain implementation files as their respective security layers are developed.

The repository is being built incrementally. Empty directories are not yet completed security implementations.

## 6. Kubernetes Application Deployment

### 6.1 Baseline Nginx application

An Nginx deployment was initially created in the `defense-lab` namespace as a basic Kubernetes deployment and service connectivity exercise.

Deployment:

- Name: `nginx-app`
- Namespace: `defense-lab`
- Replicas: 2
- Image: `nginx:1.27-alpine`

Service:

- Name: `nginx-service`
- Type: NodePort
- Service port: 80
- NodePort: 32543

Inspect the deployment:

```bash
kubectl get deployments -n defense-lab
kubectl get pods -n defense-lab
kubectl get services -n defense-lab
```

Access it locally using port-forwarding:

```bash
kubectl port-forward service/nginx-service 8081:80 -n defense-lab
```

Open:

```text
http://localhost:8081
```

The following screenshots document the initial local connectivity checks.

![Localhost curl test](screenshots/1-localhost-curl.png)

![Localhost website](screenshots/2-localhost-website.png)

This Nginx workload is a baseline connectivity exercise. OWASP Juice Shop is the primary application used for the security lab.

### 6.2 Create the Juice Shop namespace

Create the namespace using an idempotent command:

```bash
kubectl create namespace juice-shop --dry-run=client -o yaml | kubectl apply -f -
```

Verify:

```bash
kubectl get namespaces
```

![Juice Shop namespace](screenshots/4-namespace.png)

### 6.3 Check cluster resources and Metrics Server

Check available cluster resources:

```bash
kubectl top nodes
```

The Metrics Server is used to provide resource metrics to Kubernetes.

The following screenshots record the Metrics Server and cluster resource checks performed during the lab setup.

![Enable Metrics Server and check available resources](screenshots/5-enable-metrics-server-and-check-available-resources.png)

![Metrics Server logs](screenshots/6-1-check-metrics-server-logs.png)

![Metrics Server logs](screenshots/6-2-check-metrics-server-logs.png)

![Kubernetes Pods](screenshots/6-3-kubectl-get-pods.png)

### 6.4 Deploy Juice Shop

Manifest:

`application/juice-shop-deployment.yaml`

The deployment uses:

- Image: `docker.io/bkimminich/juice-shop@sha256:4ad6595d7d2163136f8e54aaf6a38dea37aa1d470f46cd4da1160e659f6ccccd`
- Replicas: 1
- Container port: 3000
- CPU request: 100m
- Memory request: 256Mi
- CPU limit: 500m
- Memory limit: 512Mi

Apply the manifest:

```bash
kubectl apply -f application/juice-shop-deployment.yaml
```

Check the deployment:

```bash
kubectl get deployments -n juice-shop
```

Check the Pod:

```bash
kubectl get pods -n juice-shop -o wide
```

![Create and apply the Juice Shop deployment](screenshots/7-create-and-apply-the-juice-shop-deployment.png)

### 6.5 Create the Juice Shop Service

Manifest:

`application/juice-shop-service.yaml`

The Service is configured as:

- Name: `juice-shop-service`
- Namespace: `juice-shop`
- Type: ClusterIP
- Service port: 3000
- Target port: 3000

Apply:

```bash
kubectl apply -f application/juice-shop-service.yaml
```

Verify:

```bash
kubectl get services -n juice-shop
```

![Create a Kubernetes Service](screenshots/8-create-a-kubernetes-service.png)

### 6.6 Access the application

Use local port-forwarding:

```bash
kubectl port-forward -n juice-shop service/juice-shop-service 3001:3000
```

Open the application:

```text
http://localhost:3001
```

Keep the port-forward terminal running while accessing the website.

![Juice Shop website](screenshots/9-juice-shop-website.png)

The application storefront is shown below.

![OWASP Juice Shop storefront](screenshots/10-juice-shop-storefront.png)

Stop port-forwarding with:

```text
Ctrl + C
```

To access the application again, start the port-forward command in a terminal.

## 7. Container Image Inspection

Before applying image security controls, the original application image was inspected.

### Inspect the Juice Shop image

Check images available inside Minikube:

```bash
minikube ssh -- sudo crictl images
```

Inspect the Juice Shop image metadata:

```bash
minikube ssh -- sudo crictl inspecti docker.io/bkimminich/juice-shop@sha256:4ad6595d7d2163136f8e54aaf6a38dea37aa1d470f46cd4da1160e659f6ccccd | head -80
```

The following screenshots document the image inspection process.

![Inspect the Juice Shop image](screenshots/11-inspect-the-juice-shop-image.png)

![Measure the original image size](screenshots/12-measure-the-original-image-size.png)

![Inspect the existing image metadata](screenshots/13-inspect-the-existing-image-metadata.png)

Check the image used by the running Pod:

```bash
kubectl get pods -n juice-shop \
  -o jsonpath='{.items[0].spec.containers[0].image}{"\n"}{.items[0].status.containerStatuses[0].imageID}{"\n"}'
```

The image digest recorded during the baseline scan was:

```text
sha256:4ad6595d7d2163136f8e54aaf6a38dea37aa1d470f46cd4da1160e659f6ccccd
```

The full image reference used for the baseline scan was:

```text
docker.io/bkimminich/juice-shop@sha256:4ad6595d7d2163136f8e54aaf6a38dea37aa1d470f46cd4da1160e659f6ccccd
```

Using an immutable digest makes the scan reproducible against the same image artifact.

### Image optimization investigation

The official Juice Shop Dockerfile was inspected before considering any custom image build.

The Dockerfile uses:

1. A Node.js installer/build stage.
2. Production-only dependency installation.
3. Removal of unnecessary frontend files.
4. SBOM generation.
5. A distroless Node.js 24 Debian 13 runtime.
6. A non-root runtime user with UID 65532.

Because the official image already uses a multi-stage build and a distroless runtime, this project will preserve the original image rather than rebuilding it merely to claim a size reduction.

No image optimization is claimed at this stage.

## 8. Layer 1 — Container Image Vulnerability Scanning with Trivy

### Objective

Identify known vulnerabilities in the original Juice Shop container image.

Trivy was selected because it can inspect operating-system packages and application dependencies in container images.

### Trivy installation

The installed version is:

```text
Version: 0.77.0
```

Check the executable:

```bash
which trivy
```

Check the version:

```bash
trivy --version
```

The original Trivy installation and scanning process are documented in the following screenshots.

![Trivy scan of the original image](screenshots/14-trivy-scan-the-original-image.png)

### Update the vulnerability database

```bash
trivy image --download-db-only
```

This downloads the vulnerability database required for scanning.

![Update Trivy vulnerability database](screenshots/15-update-trivys-vulnerability-database.png)

### Install and verify Trivy 0.77.0

The installation and version verification steps are recorded below.

![Download, remove, install and verify Trivy 0.77.0](screenshots/16-download-remove-install-verify-trivy-0.77.0.png)

### Refresh the vulnerability database

```bash
trivy image --download-db-only
```

![Refresh the vulnerability database](screenshots/17-refresh-the-vulnerability-database.png)

### Prepare the exact Juice Shop image for scanning

The scan uses the exact image artifact identified by its immutable digest.

![Prepare the exact Juice Shop image for scanning](screenshots/18-prepare-the-exact-juice-shop-image-for-scanning.png)

### Export the original Juice Shop image

The original image was exported during the preparation and inspection process.

![Export the original Juice Shop image](screenshots/19-export-the-original-juice-shop-image.png)

### Verify the image inside Minikube

Check the image available in the Minikube container runtime:

```bash
minikube ssh -- sudo crictl images
```

![Image present inside Minikube](screenshots/20-image-present-inside-minikube.png)

### Identify the exact running image digest

```bash
kubectl get pods -n juice-shop \
  -o jsonpath='{.items[0].status.containerStatuses[0].imageID}{"\n"}'
```

![Identify the exact running image digest](screenshots/21-identify-the-exact-running-image-digest.png)

### Run the baseline scan

The scan was performed against the exact immutable image digest.

```bash
trivy image \
  --scanners vuln \
  --severity HIGH,CRITICAL \
  --format table \
  docker.io/bkimminich/juice-shop@sha256:4ad6595d7d2163136f8e54aaf6a38dea37aa1d470f46cd4da1160e659f6ccccd
```

Command explanation:

| Option | Meaning |
|---|---|
| `image` | Scan a container image |
| `--scanners vuln` | Enable vulnerability scanning |
| `--severity HIGH,CRITICAL` | Display only HIGH and CRITICAL findings |
| `--format table` | Display a readable table |
| Image digest | Identify the exact image being scanned |

![Scan the original Juice Shop image](screenshots/22-scan-the-original-juice-shop-image.png)

### Baseline scan findings

The scan identified the following HIGH and CRITICAL findings:

| Scan target | Findings |
|---|---:|
| Debian 13.8 operating system packages | 1 |
| Node.js application dependencies | 61 |
| **Total** | **62** |

Severity distribution:

| Severity | Findings |
|---|---:|
| HIGH | 52 |
| CRITICAL | 10 |
| **Total** | **62** |

These numbers represent the selected HIGH and CRITICAL severity filter. They do not represent every vulnerability at every severity.

A vulnerability finding does not automatically establish exploitability. Further analysis is required to understand affected components, dependency usage, reachability and available fixes.

The original application is intentionally vulnerable, so the scan results are retained as a baseline rather than presented as evidence that the application is secure.

### Save the scan report in JSON format

Create the reports directory:

```bash
mkdir -p reports
```

Generate the JSON report:

```bash
trivy image \
  --scanners vuln \
  --severity HIGH,CRITICAL \
  --format json \
  --output reports/juice-shop-original.json \
  docker.io/bkimminich/juice-shop@sha256:4ad6595d7d2163136f8e54aaf6a38dea37aa1d470f46cd4da1160e659f6ccccd
```

Check the generated report:

```bash
ls -lh reports/juice-shop-original.json
```

![Save the baseline report](screenshots/23-save-the-baseline-report.png)

### Verify the JSON report

```bash
python3 - <<'PY'
import json

with open("reports/juice-shop-original.json") as file:
    report = json.load(file)

print("Artifact:", report.get("ArtifactName"))
print("Results found:", len(report.get("Results", [])))

for result in report.get("Results", []):
    print("\nTarget:", result.get("Target"))
    print("Type:", result.get("Type"))
    print("Vulnerabilities:", len(result.get("Vulnerabilities", [])))
PY
```

Verified output:

```text
Results found: 2

Target: docker.io/bkimminich/juice-shop@sha256:4ad6595d7d2163136f8e54aaf6a38dea37aa1d470f46cd4da1160e659f6ccccd (debian 13.8)
Type: debian
Vulnerabilities: 1

Target: Node.js
Type: node-pkg
Vulnerabilities: 61
```

![Verify the report contents](screenshots/24-verify-the-report-contents.png)

### Baseline artifact

The report is stored at:

```text
reports/juice-shop-original.json
```

Recorded file size during the initial scan:

```text
715 KB
```

Scan date:

```text
11 December 2026
```

The report is a point-in-time snapshot. Vulnerability database updates may produce different results in future scans.

## 9. Kubernetes Workload Security Hardening

### Objective

Apply Kubernetes-level security restrictions to the Juice Shop Pod without modifying the original application image.

The official Juice Shop image already uses UID 65532. Kubernetes security settings are added to explicitly enforce the intended runtime restrictions.

### Security context configuration

The deployment manifest:

`application/juice-shop-deployment.yaml`

Includes the following Pod-level security context:

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 65532
  seccompProfile:
    type: RuntimeDefault
```

The container-level security context:

```yaml
securityContext:
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL
```

### Explanation

| Setting | Purpose |
|---|---|
| `runAsNonRoot: true` | Prevents the container from running as root |
| `runAsUser: 65532` | Specifies the non-root UID |
| `seccompProfile: RuntimeDefault` | Uses the runtime's default seccomp profile |
| `allowPrivilegeEscalation: false` | Prevents privilege escalation |
| `capabilities.drop: ALL` | Drops all Linux capabilities from the container |

### Validate before applying

```bash
kubectl apply --dry-run=server -f application/juice-shop-deployment.yaml
```

Verified output:

```text
deployment.apps/juice-shop configured (server dry run)
```

A server-side dry run validates the manifest through the Kubernetes API server without persisting the changes.

The deployment YAML validation and security configuration changes are documented below.

![Update the deployment YAML and validate the Kubernetes manifest](screenshots/25-update-the-deployment-yaml-validate-the-kubernetes-manifest.png)

### Apply the security configuration

```bash
kubectl apply -f application/juice-shop-deployment.yaml
```

### Verify the rollout

```bash
kubectl rollout status deployment/juice-shop -n juice-shop
```

### Verify Pod readiness

```bash
kubectl get pods -n juice-shop
```

Verified Pod state:

```text
READY   STATUS
1/1     Running
```

![Apply security settings and verify rollout](screenshots/26-apply-the-security-settings-and-rollout-.png)

### Verify the configured security contexts

```bash
kubectl get pod -n juice-shop \
  -l app=juice-shop \
  -o jsonpath='{.items[0].spec.securityContext}{"\n"}{.items[0].spec.containers[0].securityContext}{"\n"}'
```

Verified configuration:

```json
{"runAsNonRoot":true,"runAsUser":65532,"seccompProfile":{"type":"RuntimeDefault"}}
{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]}}
```

### Verify the actual process UID and GID

The Juice Shop runtime image is distroless. It does not include common Linux utilities such as `id`, `sh`, `bash` or `ls`.

Therefore, the following command is not expected to work:

```bash
kubectl exec -n juice-shop deployment/juice-shop -- id
```

Instead, use the Node.js executable already available inside the container to inspect `/proc/1/status`.

```bash
kubectl exec -n juice-shop deployment/juice-shop -- \
  /nodejs/bin/node -e \
  "console.log(require('fs').readFileSync('/proc/1/status','utf8').split('\n').filter(x => /^(Uid|Gid):/.test(x)).join('\n'))"
```

Verified output:

```text
Uid:    65532   65532   65532   65532
Gid:    65532   65532   65532   65532
```

This confirms that the running application process has UID 65532 and GID 65532.

![Check Pod status and verify the actual process UID](screenshots/27-check-pod-status-verify-the-actual-process-uid.png)

### Current verification status

| Control | Status |
|---|---|
| Pod running | Verified |
| `runAsNonRoot` | Configured |
| UID 65532 | Configured and verified |
| RuntimeDefault seccomp | Configured |
| Privilege escalation disabled | Configured |
| All Linux capabilities dropped | Configured |

The actual process identity was verified. The remaining security restrictions have been configured but have not yet been independently tested individually.

### Validate Kubernetes YAML files

The Kubernetes manifests were also validated as part of the deployment preparation.

![Validate all Kubernetes YAML files](screenshots/28-validate-all-kubernetes-yaml-files.png)

## 10. Troubleshooting Notes

### Distroless images and missing utilities

A distroless image does not contain a complete shell environment.

For example:

```bash
kubectl exec -n juice-shop deployment/juice-shop -- id
```

May return:

```text
exec: "id": executable file not found in $PATH
```

This is not evidence of a failed deployment.

Use available application runtime tools, such as Node.js, for appropriate diagnostic tasks.

### Check application Pod status

```bash
kubectl get pods -n juice-shop -o wide
```

### Inspect application logs

```bash
kubectl logs -n juice-shop deployment/juice-shop
```

### Inspect deployment details

```bash
kubectl describe deployment juice-shop -n juice-shop
```

### Inspect Service details

```bash
kubectl describe service juice-shop-service -n juice-shop
```

### Check application access

```bash
kubectl port-forward -n juice-shop service/juice-shop-service 3001:3000
```

Then open:

```text
http://localhost:3001
```

## 11. Implementation Roadmap

The project is being developed in stages. A security layer is marked complete only after implementation and verification.

### Phase 1 — Kubernetes Security Foundation

- [x] Inspect the local Kubernetes environment.
- [x] Verify the Minikube cluster.
- [x] Create the project directory structure.
- [x] Deploy baseline Nginx application.
- [x] Deploy OWASP Juice Shop.
- [x] Expose Juice Shop through a local ClusterIP Service.
- [x] Access the application using local port-forwarding.
- [x] Inspect the original container image.
- [x] Install Trivy.
- [x] Update the Trivy vulnerability database.
- [x] Perform the original image vulnerability scan.
- [x] Save and verify the JSON baseline report.
- [x] Configure Kubernetes Pod security context.
- [x] Verify the Juice Shop process runs as UID 65532.
- [ ] Independently test the configured container security restrictions.
- [ ] Implement Kubernetes RBAC.
- [ ] Implement Kyverno admission policies.
- [ ] Implement and test NetworkPolicies.

### Phase 2 — Software Supply Chain Security

- [ ] Install and configure Cosign.
- [ ] Sign container images.
- [ ] Verify image signatures.
- [ ] Enforce trusted image deployment using Kyverno.
- [ ] Create Tekton Pipelines.
- [ ] Integrate image scanning into Tekton.
- [ ] Integrate image signing and verification into the pipeline.
- [ ] Document pipeline execution and verification.

### Phase 3 — Runtime and Application Security

- [ ] Configure Falco.
- [ ] Test runtime detection rules.
- [ ] Configure HashiCorp Vault.
- [ ] Integrate application secrets with Vault.
- [ ] Configure Istio.
- [ ] Enable and verify mutual TLS.

### Phase 4 — Infrastructure and Node Security

- [ ] Run kube-bench.
- [ ] Review CIS benchmark findings.
- [ ] Identify relevant node hardening improvements.
- [ ] Automate selected improvements using Ansible.
- [ ] Verify the resulting configurations.

## 12. Git and GitHub Workflow

The project source code, Kubernetes manifests, documentation and scan reports are maintained in Git.

GitHub repository:

https://github.com/withmalathi/kubernetes-defense-in-depth

Primary branch:

```text
main
```

### Check repository status

```bash
git status
```

Check changed files:

```bash
git status --short
```

### Review changes

```bash
git diff
```

### Stage the updated README

```bash
git add README.md
```

Review staged changes:

```bash
git diff --cached
```

### Commit changes

```bash
git commit -m "Update project documentation and add screenshots"
```

### Push changes to GitHub

```bash
git push origin main
```

### Check commit history

```bash
git log --oneline
```

Do not commit credentials, private keys, access tokens, local environment files or confidential information.

## 13. Documentation and Presentation Guidelines

Each security layer should be documented consistently.

Every implementation should explain:

1. **What:** What security control is being implemented?
2. **Why:** What risk does it address?
3. **Where:** Which Kubernetes namespace, resource or project directory is involved?
4. **Prerequisites:** Which tools or configurations are required?
5. **Configuration:** What YAML or configuration files are used?
6. **Command:** What command is executed, and what does it do?
7. **Result:** What output should be expected?
8. **Verification:** How do we prove that the control works?
9. **Testing:** What security behavior is tested?
10. **Cleanup:** How can the lab resources be safely removed?
11. **Troubleshooting:** What common issues can occur?

Only actual implementation results should be reported as completed.

Screenshots should demonstrate real application functionality, configuration, scan results, successful deployments and verification evidence.

## 14. Important Project Boundaries

This is a local Kubernetes learning and demonstration project.

- Keep the intentionally vulnerable Juice Shop application local.
- Do not expose the application publicly.
- Do not publish credentials or secrets.
- Do not claim that vulnerability scanning alone makes an application secure.
- Do not claim that Kubernetes controls fix vulnerabilities in application source code.
- Do not mark tools or security layers complete until they have been implemented and tested.
- Preserve the original image digest and scan report as the baseline for future comparisons.
- Keep the Minikube cluster and existing workloads intact while implementing additional controls.

## 15. Project Objective

The final objective is to build a reproducible, documented Kubernetes Defense-in-Depth lab demonstrating how multiple security controls work together.

The project should help another learner understand not just which tools are used, but also:

- What security problem each tool addresses.
- How the control is implemented.
- How it interacts with Kubernetes.
- How to test whether it works.
- How to verify the result.
- What limitations remain.

**The goal is a practical, verifiable DevSecOps security implementation — not simply a collection of installed tools.**