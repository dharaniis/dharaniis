# Dharani I S

**DevOps · Cloud Engineering · SRE · Platform Engineering**

Computer Science undergraduate at VIT University, Vellore, transitioning from Full Stack and Flutter development into DevOps and Cloud Engineering. Focused on Linux systems, containerization, Infrastructure as Code, Kubernetes, CI/CD automation, and observability through cloud-native projects and a self-hosted homelab.

---

## Technical Skills

| Category | Technologies |
| :--- | :--- |
| **DevOps & CI/CD** | Docker, Kubernetes, Terraform, Ansible, Jenkins, GitHub Actions, GitLab CI/CD, Helm, ArgoCD |
| **Cloud & Infrastructure** | AWS (EKS, ECR, VPC, IAM, S3), Linux, Bash, NGINX, Proxmox VE, Networking |
| **Monitoring & Observability** | Prometheus, Grafana, Loki, Node Exporter, Grafana Alloy |
| **Development** | Python, JavaScript, TypeScript, React, Next.js, Node.js, Express.js, Flutter |
| **Databases & Tools** | PostgreSQL, Redis, Git, GitHub, Maven, Nexus, SonarQube |

---

## Featured Projects

### GitOps Deployment Platform (AWS EKS, Terraform, Helm, ArgoCD, GitHub Actions)
End-to-end cloud-native delivery platform for a multi-tier Java Spring MVC application:
- **[vprofile-infra](https://github.com/dharaniis/vprofile-infra)** — Provisions AWS VPC, IAM/IRSA, Amazon EKS, and EBS CSI driver via Terraform with S3 remote state.
- **[vprofile-helm](https://github.com/dharaniis/vprofile-helm)** — Packages the multi-tier stack (Tomcat, MySQL, Memcached, RabbitMQ) with Helm and manages automated GitOps sync via ArgoCD and AWS ALB Ingress.
- **[vprofile-app](https://github.com/dharaniis/vprofile-app)** — GitHub Actions CI/CD pipeline running Maven verification, Checkstyle, SonarQube quality gates, multi-stage Docker builds, Amazon ECR pushes, and automated GitOps manifest updates.
- **[actionprofile](https://github.com/dharaniis/actionprofile)** — Multi-stage CI/CD pipeline integrating Maven builds, Checkstyle, Trivy filesystem vulnerability scanning, and Amazon ECR image publishing.

### [Homelab Infrastructure & Automation](https://github.com/dharaniis/homelab-as-code)
Production-style self-hosted infrastructure on Proxmox VE and Debian LXCs managed as code:
- Centralizes Docker Compose stacks across dedicated `media`, `cloud`, and `monitor` LXC hosts.
- Automates multi-host deployments, rolling updates, and system upgrades using Ansible playbooks.
- Runs a full observability stack with Prometheus, Grafana, Loki, Grafana Alloy, Node Exporter, cAdvisor, Blackbox Exporter, and PVE/SNMP exporters.

### [Arjun Site](https://github.com/dharaniis/arjun-site)
Full-stack portfolio and blog platform with CRUD capabilities built with React, TypeScript, Node.js, Express, Prisma ORM, and PostgreSQL, deployed across Vercel, Render, and Supabase.

---

## GitHub Activity

<p align="left">
  <img src="https://github-readme-stats.vercel.app/api?username=dharaniis&show_icons=true&hide_border=true&theme=github_dark" alt="Dharani I S GitHub Stats" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=dharaniis&layout=compact&hide_border=true&theme=github_dark" alt="Top Languages" height="165" />
</p>

---

## Connect

- **LinkedIn:** [linkedin.com/in/dharani-is](https://linkedin.com/in/dharani-is)
- **GitHub:** [github.com/dharaniis](https://github.com/dharaniis)
- **Resume:** [View Resume](https://drive.google.com/file/d/1rAscucd4B7B_6iKrYrd589G2bsgRnIEb/view?usp=sharing)
