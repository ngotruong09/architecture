# "X as Code": Infrastructure, Config, Pipeline, Deploy, Policy… as Code

> Tài liệu tổng hợp (không thuộc bài giảng). Mục đích:
> - giải thích **bản chất chung** của họ khái niệm "… as Code";
> - với từng loại, đưa **ví dụ cụ thể**, **use case** và **công cụ đang có trên thị trường** (tình hình cuối 2026).
>
> Liên quan: [deployment/05 – công cụ DevOps](../deployment/05-devops-automation-tools.md) · [deployment/07 – idempotency, declarative](../deployment/07-scripted-deployment-idempotency.md) · [deployment/11 – Dockerfile](../deployment/11-dockerfile-layers-build.md) · [deployment/14 – Infrastructure as Code](../deployment/14-cloud-infrastructure-as-code.md) · [deployment/25–28 – chiến lược deploy](../deployment/25-rolling-update-strategy.md)

---

## Mục lục

1. [Bản chất chung của "as Code"](#1-bản-chất-chung-của-as-code)
2. [Bản đồ: "as Code" nằm ở đâu trong vòng đời ứng dụng](#2-bản-đồ-as-code-nằm-ở-đâu-trong-vòng-đời-ứng-dụng)
3. [Infrastructure as Code (IaC)](#3-infrastructure-as-code-iac)
4. [Configuration as Code](#4-configuration-as-code)
5. [Image / Environment as Code](#5-image--environment-as-code)
6. [Pipeline as Code (CI/CD as Code)](#6-pipeline-as-code-cicd-as-code)
7. [Deployment as Code và GitOps](#7-deployment-as-code-và-gitops)
8. [Policy as Code và Compliance as Code](#8-policy-as-code-và-compliance-as-code)
9. [Security as Code và Secrets as Code](#9-security-as-code-và-secrets-as-code)
10. [Database / Schema as Code](#10-database--schema-as-code)
11. [Observability / Monitoring as Code](#11-observability--monitoring-as-code)
12. [Docs as Code và Diagrams as Code](#12-docs-as-code-và-diagrams-as-code)
13. [Các "as Code" khác](#13-các-as-code-khác)
14. [Ví dụ end-to-end: một repo áp dụng "Everything as Code"](#14-ví-dụ-end-to-end-một-repo-áp-dụng-everything-as-code)
15. [Best practices và anti-patterns](#15-best-practices-và-anti-patterns)
16. [Bảng tra cứu nhanh công cụ](#16-bảng-tra-cứu-nhanh-công-cụ)
17. [Ý chính](#-ý-chính)

---

## 1. Bản chất chung của "as Code"

### 1.1. Định nghĩa một câu

> **"X as Code"** nghĩa là: thay vì làm X **bằng tay** (click trên console, SSH vào gõ lệnh, sửa file trực tiếp trên server, chỉnh dashboard bằng chuột), ta **mô tả X bằng file văn bản**. File đó được:
> - **lưu trong Git**;
> - **review** qua Pull Request;
> - **kiểm thử tự động**;
> - **áp dụng tự động** bởi một công cụ.

Chữ "Code" ở đây **không** có nghĩa là "phải viết bằng ngôn ngữ lập trình". Nó có nghĩa là **đối xử với X giống hệt cách ta đối xử với source code**.

![ClickOps so với As Code](images/01-clickops-vs-as-code.png)

<sub>Nguồn Mermaid: [images/01-clickops-vs-as-code.mmd](images/01-clickops-vs-as-code.mmd)</sub>

### 1.2. Các nguyên lý cốt lõi (dùng chung cho mọi loại "as Code")

| Nguyên lý | Ý nghĩa | Lợi ích |
|---|---|---|
| **Version control** | Mọi thay đổi nằm trong Git, có commit, tác giả, thời điểm | Audit trail; rollback bằng `git revert` |
| **Code review** | Thay đổi đi qua Pull Request | Bắt lỗi sớm; chia sẻ kiến thức; four-eyes principle cho compliance |
| **Declarative** (ưu tiên) | Mô tả **trạng thái mong muốn** (*what*), không mô tả từng bước (*how*) | Công cụ tự tính phải làm gì; dễ đọc |
| **Idempotent** | Chạy 1 lần hay 100 lần đều ra cùng kết quả | Chạy lại an toàn; tự sửa sai lệch |
| **Reproducible** | Từ code dựng lại được môi trường y hệt | Disaster recovery; tạo môi trường test tạm (ephemeral) |
| **Single source of truth** | Git là nguồn sự thật, không phải trạng thái thực tế | Phát hiện **drift** (thực tế lệch khỏi code) |
| **Automation** | Máy áp dụng, người không đụng tay vào production | Giảm lỗi người; nhanh; nhất quán |
| **Testable** | Lint, unit test, policy test cho chính file cấu hình | "Shift-left": phát hiện lỗi trước khi lên prod |

### 1.3. Declarative và Imperative

![Imperative so với Declarative](images/02-imperative-vs-declarative.png)

<sub>Nguồn Mermaid: [images/02-imperative-vs-declarative.mmd](images/02-imperative-vs-declarative.mmd)</sub>

- **Declarative**: Terraform, CloudFormation, Kubernetes YAML, Puppet, Ansible (phần lớn module).
- **Imperative / ngôn ngữ lập trình**: shell script, Pulumi, AWS CDK. Pulumi và CDK dùng ngôn ngữ thật như TypeScript hay Python, **nhưng engine bên dưới vẫn declarative**: chương trình sinh ra một "desired state", rồi engine tính diff.

### 1.4. Push model và Pull model

| | **Push** | **Pull** (GitOps) |
|---|---|---|
| Cách chạy | CI/CD hoặc máy admin **đẩy** thay đổi vào hệ thống | Agent **chạy trong** hệ thống, liên tục **kéo** trạng thái từ Git về và tự đồng bộ |
| Ví dụ | `terraform apply` trong pipeline, Ansible, `kubectl apply` từ CI | Argo CD, Flux, Puppet agent, Chef client |
| Quyền truy cập | CI phải có credential vào prod | Prod không cần mở quyền cho CI; chỉ cần đọc Git |
| Phát hiện drift | Chỉ khi chạy lại | **Liên tục**, có thể tự sửa (self-heal) |

### 1.5. Mutable và Immutable infrastructure

- **Mutable**: dựng server một lần, sau đó **sửa tại chỗ** (cài patch, đổi config). Đây là kiểu Ansible, Chef, Puppet cổ điển. Rủi ro là server dần trở thành "snowflake": không cái nào giống cái nào.
- **Immutable**: **không bao giờ sửa** server đang chạy. Muốn thay đổi thì build **image mới** (AMI, container image) rồi **thay thế** instance cũ. Đây là kiểu Packer + Terraform, Docker + Kubernetes.
- Xu hướng hiện nay: **immutable cho phần chạy ứng dụng**, còn config management dùng cho phần không thay thế được dễ dàng (máy vật lý, thiết bị mạng, máy chủ legacy).

---

## 2. Bản đồ: "as Code" nằm ở đâu trong vòng đời ứng dụng

![As Code trong vòng đời ứng dụng](images/03-as-code-in-lifecycle.png)

<sub>Nguồn Mermaid: [images/03-as-code-in-lifecycle.mmd](images/03-as-code-in-lifecycle.mmd)</sub>

| Khái niệm | Trả lời câu hỏi | File điển hình |
|---|---|---|
| Infrastructure as Code | Hạ tầng **gồm những gì**? | `*.tf`, `template.yaml` (CFN), `*.bicep`, `index.ts` (Pulumi) |
| Configuration as Code | Hệ thống/ứng dụng được **cấu hình thế nào**? | Ansible playbook, `values.yaml`, `application.yml` |
| Image as Code | Artifact chạy được **build từ đâu**? | `Dockerfile`, `*.pkr.hcl` |
| Pipeline as Code | Code đi từ commit đến prod **qua những bước nào**? | `.github/workflows/*.yml`, `Jenkinsfile`, `.gitlab-ci.yml` |
| Deployment as Code | Ứng dụng **chạy ở đâu, bao nhiêu bản, rollout ra sao**? | K8s manifests, Helm chart, Argo CD `Application`, Argo `Rollout` |
| Policy as Code | **Điều gì được phép / cấm**? | `*.rego`, Kyverno `ClusterPolicy`, Sentinel |
| Secrets as Code | Bí mật **lấy từ đâu** (không phải giá trị bí mật)? | `ExternalSecret`, file mã hóa SOPS |
| Schema as Code | Database **có cấu trúc thế nào**, đổi ra sao? | `V1__init.sql` (Flyway), changelog (Liquibase), `schema.hcl` (Atlas) |
| Observability as Code | **Đo gì, cảnh báo khi nào**? | `PrometheusRule`, dashboard JSON/Jsonnet, OpenSLO |
| Docs/Diagrams as Code | Hệ thống **được thiết kế ra sao**? | Markdown, Mermaid, PlantUML, Structurizr DSL |

---

## 3. Infrastructure as Code (IaC)

### 3.1. Bản chất

Mô tả **tài nguyên hạ tầng** bằng code, rồi để công cụ **tạo/sửa/xóa** chúng qua API của cloud hoặc hypervisor. Tài nguyên ở đây là mạng (VPC, subnet, firewall), máy (VM, K8s cluster), lưu trữ (bucket, disk), DB managed, DNS, load balancer, IAM…

Hầu hết công cụ IaC hoạt động theo vòng lặp:

![Vòng lặp plan/apply của công cụ IaC](images/04-iac-plan-apply-loop.png)

<sub>Nguồn Mermaid: [images/04-iac-plan-apply-loop.mmd](images/04-iac-plan-apply-loop.mmd)</sub>

### 3.2. Ví dụ 1: Terraform / OpenTofu (HCL, declarative)

```hcl
# versions.tf
terraform {
  required_version = ">= 1.10"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.0" }
  }
  # State lưu tập trung + khóa (locking) để 2 người không apply cùng lúc
  backend "s3" {
    bucket       = "mycompany-tfstate"
    key          = "shop/prod/terraform.tfstate"
    region       = "ap-southeast-1"
    use_lockfile = true          # S3 native locking (Terraform ≥ 1.10), thay cho DynamoDB lock table
  }
}

# variables.tf
variable "env"            { type = string }
variable "instance_count" {
  type    = number
  default = 2
}

# main.tf
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"     # module dùng lại từ Terraform Registry
  version = "~> 6.0"
  name            = "shop-${var.env}"
  cidr            = "10.0.0.0/16"
  azs             = ["ap-southeast-1a", "ap-southeast-1b"]
  public_subnets  = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnets = ["10.0.11.0/24", "10.0.12.0/24"]
}

resource "aws_instance" "web" {
  count         = var.instance_count
  ami           = data.aws_ami.al2023.id
  instance_type = "t3.medium"
  subnet_id     = module.vpc.private_subnets[count.index % 2]
  tags = { Name = "web-${var.env}-${count.index}", Env = var.env }
}

resource "aws_s3_bucket" "static" {
  bucket = "shop-${var.env}-static-assets"
}
```

```bash
terraform init
terraform plan  -var env=prod -out plan.bin   # xem trước: sẽ tạo/sửa/xóa gì
terraform apply plan.bin                       # áp dụng đúng plan đã review
```

Đổi `instance_count = 2` thành `4` rồi chạy lại: Terraform chỉ tạo **thêm 2** máy. Đó là tính declarative và idempotent.

### 3.3. Ví dụ 2: Pulumi (ngôn ngữ lập trình thật)

```typescript
// index.ts
import * as aws from "@pulumi/aws";

const env = "prod";
const sizes = { dev: 1, staging: 2, prod: 4 } as const;

// Có vòng lặp, if, function, unit test của ngôn ngữ, IDE autocomplete…
for (let i = 0; i < sizes[env]; i++) {
  new aws.ec2.Instance(`web-${i}`, {
    ami: "ami-xxxxxxxx",
    instanceType: env === "prod" ? "t3.large" : "t3.micro",
    tags: { Env: env },
  });
}

export const bucketName = new aws.s3.Bucket("static").id;
```

### 3.4. Ví dụ 3: AWS CDK sinh ra CloudFormation

```python
# app.py: CDK "synth" ra template CloudFormation, CloudFormation mới là thứ thực thi
from aws_cdk import App, Stack, aws_ec2 as ec2, aws_ecs_patterns as ecsp, aws_ecs as ecs

class ShopStack(Stack):
    def __init__(self, scope, id, **kw):
        super().__init__(scope, id, **kw)
        vpc = ec2.Vpc(self, "Vpc", max_azs=2)
        # 1 "construct" cấp cao → sinh ra hàng chục resource (ALB, ECS service, SG, IAM…)
        ecsp.ApplicationLoadBalancedFargateService(
            self, "Web", vpc=vpc, desired_count=3,
            task_image_options=ecsp.ApplicationLoadBalancedTaskImageOptions(
                image=ecs.ContainerImage.from_registry("nginx:stable")),
        )

app = App(); ShopStack(app, "shop-prod"); app.synth()
```

### 3.5. Use cases

| Use case | Mô tả |
|---|---|
| **Nhiều môi trường giống nhau** | Cùng một code, khác biến: dev/staging/prod khác nhau chỉ ở kích thước, không khác cấu trúc |
| **Disaster recovery** | Mất region thì `apply` sang region khác trong vài chục phút |
| **Ephemeral environments** | Mỗi Pull Request dựng một môi trường test riêng, merge xong thì `destroy` |
| **Multi-cloud / hybrid** | Một công cụ (Terraform/OpenTofu) quản lý AWS + Azure + Cloudflare + Datadog + GitHub… |
| **Tuân thủ & audit** | Mọi thay đổi firewall/IAM đều có PR, người duyệt, lịch sử |
| **Platform engineering** | Team platform viết **module**; team sản phẩm chỉ khai báo "tôi cần 1 Postgres" |
| **Quản lý cả SaaS** | DNS (Cloudflare), repo GitHub, user Okta, dashboard Grafana… đều có Terraform provider |

### 3.6. Công cụ trên thị trường

| Công cụ | Kiểu | Ghi chú (cuối 2026) |
|---|---|---|
| **Terraform** (HashiCorp/IBM) | HCL, declarative, multi-cloud | Phổ biến nhất. Đổi license từ MPL sang **BSL 1.1** (8/2023). **IBM hoàn tất mua HashiCorp** (2/2025). HCP Terraform là bản SaaS |
| **OpenTofu** | Fork mã nguồn mở của Terraform (MPL) | Thuộc **Linux Foundation**, tương thích phần lớn cú pháp và provider. Có tính năng riêng như mã hóa state file |
| **Pulumi** | TypeScript/Python/Go/C#/Java/YAML | Hợp với team mạnh về lập trình; test bằng framework test của ngôn ngữ |
| **AWS CloudFormation** | YAML/JSON, chỉ AWS | Managed, không cần state file riêng |
| **AWS CDK** | TS/Python/Java/C#/Go sinh ra CloudFormation | Construct cấp cao giảm code đáng kể |
| **Azure Bicep** / ARM | DSL của Azure | Bicep là cú pháp gọn hơn ARM JSON |
| **Google Infrastructure Manager** | Chạy Terraform managed trên GCP | Google đã thông báo ngừng **Deployment Manager** và khuyến nghị chuyển sang Infrastructure Manager |
| **Crossplane** | IaC **bên trong Kubernetes** (CRD + controller) | Tạo DB/bucket cloud bằng YAML K8s; reconcile liên tục kiểu GitOps |
| **Terragrunt** | Wrapper cho Terraform/OpenTofu | DRY cấu hình nhiều môi trường/nhiều account |
| **Ansible** (cloud modules) | Imperative-ish | Tạo được tài nguyên cloud, nhưng không có state file như Terraform |
| **Vagrant** | Môi trường VM local | Xem [deployment/13](../deployment/13-on-premises-deployment-vagrant.md) |

> **CDK for Terraform (CDKTF)** đã được HashiCorp ngừng phát triển (2025). Không nên chọn cho dự án mới.

---

## 4. Configuration as Code

"Configuration as Code" có **hai nghĩa**, và hay bị dùng lẫn lộn:

![Hai nghĩa của Configuration as Code](images/05-configuration-two-meanings.png)

<sub>Nguồn Mermaid: [images/05-configuration-two-meanings.mmd](images/05-configuration-two-meanings.mmd)</sub>

### 4.1. (A) Configuration management: ví dụ Ansible

```yaml
# playbooks/web.yml: đảm bảo mọi web server có nginx với config chuẩn
- name: Configure web servers
  hosts: web                     # nhóm máy trong inventory
  become: true
  vars:
    worker_connections: 4096
  tasks:
    - name: Install nginx
      ansible.builtin.package:
        name: nginx
        state: present            # declarative: "phải có", chạy lại không cài 2 lần

    - name: Deploy nginx.conf from template
      ansible.builtin.template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        validate: "nginx -t -c %s"    # kiểm tra cú pháp TRƯỚC khi ghi đè
      notify: Reload nginx            # chỉ reload KHI file thực sự thay đổi

    - name: Ensure nginx running and enabled
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: Reload nginx
      ansible.builtin.service: { name: nginx, state: reloaded }
```

```bash
ansible-playbook -i inventory/prod.ini playbooks/web.yml --check --diff   # dry-run, xem diff
ansible-playbook -i inventory/prod.ini playbooks/web.yml                  # áp dụng
```

Ví dụ tương đương bằng **Puppet**, kiểu declarative thuần và pull model qua agent:

```puppet
package { 'nginx': ensure => installed }
file    { '/etc/nginx/nginx.conf':
  content => template('web/nginx.conf.erb'),
  require => Package['nginx'],
  notify  => Service['nginx'],
}
service { 'nginx': ensure => running, enable => true }
```

### 4.2. (B) Application config as code: ví dụ Kustomize overlay

```
k8s/
├── base/                         # cấu hình CHUNG cho mọi môi trường
│   ├── deployment.yaml
│   ├── configmap.yaml            # LOG_LEVEL=info, CACHE_TTL=60
│   └── kustomization.yaml
└── overlays/
    ├── dev/kustomization.yaml    # chỉ ghi phần KHÁC: replicas=1, LOG_LEVEL=debug
    └── prod/kustomization.yaml   # replicas=6, CACHE_TTL=300, resource limits lớn hơn
```

```yaml
# overlays/prod/kustomization.yaml
resources: [../../base]
replicas:
  - name: order-service
    count: 6
configMapGenerator:
  - name: order-config
    behavior: merge
    literals:
      - CACHE_TTL=300
      - DB_POOL_SIZE=50
images:
  - name: registry.example.com/order-service
    newTag: "1.8.3"
```

```bash
kubectl kustomize overlays/prod     # render ra YAML cuối cùng để review/diff
```

### 4.3. Use cases

- Hàng trăm server **cấu hình đồng nhất**: hardening OS, NTP, agent giám sát, user/SSH key.
- **Patch** bảo mật hàng loạt có kiểm soát (rolling theo batch).
- Cấu hình **thiết bị mạng**: switch, router, firewall (xem mục 13).
- Ứng dụng có **nhiều môi trường**: config khác nhau được quản lý tường minh, không sửa tay trên server.
- **Feature flags as code**: bật/tắt tính năng theo môi trường hoặc theo % người dùng, có lịch sử thay đổi.

### 4.4. Công cụ

| Nhóm | Công cụ |
|---|---|
| Config management (server) | **Ansible** (Red Hat/IBM, agentless, push qua SSH, phổ biến nhất hiện nay), **Puppet** (Perforce, agent, pull), **Chef** (Progress, Ruby DSL), **Salt** (Broadcom, sau thương vụ VMware) |
| Config ứng dụng trên K8s | **Helm** (templating + package), **Kustomize** (patch/overlay, tích hợp sẵn `kubectl`), ConfigMap |
| Config server tập trung | Spring Cloud Config (backend Git), Consul KV, etcd, AWS AppConfig, Azure App Configuration |
| Ngôn ngữ cấu hình có kiểu/validate | **CUE**, **Jsonnet**, **KCL** (CNCF), **Pkl** (Apple), Dhall. Giải quyết việc YAML không có kiểu dữ liệu, không có logic, dễ lặp |
| Feature flags | OpenFeature (chuẩn CNCF), LaunchDarkly, Unleash, Flagsmith, flagd |

---

## 5. Image / Environment as Code

### 5.1. Bản chất

Mô tả **cách build ra artifact chạy được**, như container image hay VM image, bằng file. Nhờ vậy ai build cũng ra **cùng một kết quả**, và đây là nền tảng của **immutable infrastructure**.

### 5.2. Ví dụ: Dockerfile multi-stage

```dockerfile
# Stage 1: build
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY pom.xml .
RUN mvn -q dependency:go-offline          # layer cache: chỉ chạy lại khi pom.xml đổi
COPY src ./src
RUN mvn -q package -DskipTests

# Stage 2: runtime gọn, không có JDK/Maven
FROM eclipse-temurin:21-jre
RUN useradd -r app
USER app                                  # không chạy bằng root
COPY --from=build /src/target/app.jar /app/app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

Xem thêm về layer và build cache ở [deployment/11](../deployment/11-dockerfile-layers-build.md).

### 5.3. Ví dụ: Packer build VM image (AMI)

```hcl
source "amazon-ebs" "web" {
  region        = "ap-southeast-1"
  instance_type = "t3.small"
  source_ami_filter { /* Amazon Linux 2023 mới nhất */ }
  ami_name      = "web-base-{{timestamp}}"
}

build {
  sources = ["source.amazon-ebs.web"]
  provisioner "ansible" { playbook_file = "playbooks/web.yml" }   # dùng lại Ansible ở mục 4
}
```

Sau đó Terraform dùng AMI mới để **thay** instance cũ (immutable), thay vì SSH vào sửa.

### 5.4. Dev Environment as Code

```jsonc
// .devcontainer/devcontainer.json: dev mới clone repo là có môi trường y hệt
{
  "image": "mcr.microsoft.com/devcontainers/java:21",
  "features": { "ghcr.io/devcontainers/features/node:1": { "version": "22" } },
  "postCreateCommand": "mvn -q dependency:go-offline",
  "forwardPorts": [8080]
}
```

### 5.5. Công cụ

- **Container image**: Dockerfile/Containerfile, BuildKit/`docker buildx`, Buildah, **Cloud Native Buildpacks** (không cần Dockerfile), Jib (Java), ko (Go).
- **VM image**: **Packer**, EC2 Image Builder, Azure Image Builder.
- **Môi trường dev**: Dev Containers, Docker Compose, **Nix / Devbox / devenv** (reproducible mạnh nhất), GitHub Codespaces, Gitpod/Ona.

---

## 6. Pipeline as Code (CI/CD as Code)

### 6.1. Bản chất

Định nghĩa **các bước build–test–release–deploy** bằng file **nằm cùng repo** với code ứng dụng, thay vì cấu hình job bằng UI như Jenkins thời "freestyle job". Nhờ vậy pipeline cũng được version, review và rollback như code. Mỗi branch có thể có pipeline khác nhau.

### 6.2. Ví dụ: GitHub Actions

```yaml
# .github/workflows/ci-cd.yml
name: ci-cd
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read
  id-token: write          # OIDC: lấy credential cloud tạm thời, KHÔNG lưu access key tĩnh

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: "21", cache: maven }
      - run: mvn -B verify                     # unit + integration test

  build-image:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/build-push-action@v6
        with:
          push: true
          tags: registry.example.com/order-service:${{ github.sha }}
      - name: Scan image
        run: trivy image --exit-code 1 --severity CRITICAL registry.example.com/order-service:${{ github.sha }}

  deploy-staging:
    needs: build-image
    runs-on: ubuntu-latest
    environment: staging        # environment có thể yêu cầu người duyệt (manual approval)
    steps:
      - run: echo "cập nhật tag image trong repo GitOps → Argo CD tự deploy (mục 7)"
```

### 6.3. Ví dụ: Jenkinsfile (declarative pipeline)

```groovy
pipeline {
  agent { kubernetes { yamlFile 'ci/pod.yaml' } }
  stages {
    stage('Test')  { steps { sh 'mvn -B verify' } }
    stage('Build') { steps { sh 'docker build -t $IMAGE:$GIT_COMMIT .' } }
    stage('Deploy prod') {
      when { branch 'main' }
      input { message 'Deploy lên production?' }     // cổng duyệt thủ công
      steps { sh './deploy.sh prod' }
    }
  }
  post { failure { slackSend message: "Build lỗi: ${env.BUILD_URL}" } }
}
```

### 6.4. Use cases

- **CI** cho mọi PR: lint, test, build, scan bảo mật. Không qua thì không được merge.
- **CD**: tự động deploy dev/staging; prod có cổng duyệt.
- **IaC pipeline**: PR thì `terraform plan` và comment kết quả vào PR; merge thì `apply`. Atlantis và các công cụ TACOS chuyên việc này.
- **Release tự động**: tạo changelog, tag version, publish package.
- **Reusable workflow / template**: team platform viết pipeline chuẩn, các team khác `include`/`uses` lại.

### 6.5. Công cụ

| Công cụ | Đặc điểm |
|---|---|
| **GitHub Actions** | Tích hợp GitHub, marketplace action rất lớn |
| **GitLab CI/CD** | `.gitlab-ci.yml`, tích hợp sẵn registry, security scan, environment |
| **Jenkins** | Lâu đời, plugin nhiều; `Jenkinsfile` (Groovy). Vẫn rất phổ biến ở doanh nghiệp/on-prem |
| **Azure Pipelines** | `azure-pipelines.yml`, mạnh với hệ sinh thái Microsoft |
| **Tekton** | Pipeline chạy **native trên Kubernetes** (CRD), CD Foundation |
| **CircleCI, Buildkite, Bitbucket Pipelines, Drone/Woodpecker** | Các lựa chọn SaaS / self-hosted khác |
| **Dagger** | Viết pipeline bằng Go/Python/TS, chạy giống nhau ở local và trên mọi CI |
| **Atlantis, Spacelift, env0, Scalr, HCP Terraform** | Chuyên pipeline cho IaC ("TACOS"): plan/apply theo PR, policy, drift detection |

---

## 7. Deployment as Code và GitOps

### 7.1. Bản chất

"Deploy as Code" mô tả **ứng dụng chạy như thế nào** bằng file:
- image version nào;
- bao nhiêu replica;
- resource bao nhiêu;
- expose qua service/ingress nào;
- **chiến lược rollout** nào: rolling, canary, blue-green;
- khi nào **tự động rollback**.

**GitOps** là cách vận hành Deployment as Code theo **pull model**. Theo OpenGitOps, GitOps có 4 nguyên tắc:
1. **Declarative**: trạng thái mong muốn được mô tả declarative.
2. **Versioned and immutable**: lưu trong Git, có lịch sử đầy đủ.
3. **Pulled automatically**: agent tự kéo trạng thái từ Git.
4. **Continuously reconciled**: agent liên tục so sánh và sửa drift.

![Luồng GitOps](images/06-gitops-flow.png)

<sub>Nguồn Mermaid: [images/06-gitops-flow.mmd](images/06-gitops-flow.mmd)</sub>

### 7.2. Ví dụ: Helm chart values và Argo CD Application

```yaml
# gitops-repo/apps/order-service/values-prod.yaml
image:
  repository: registry.example.com/order-service
  tag: "1.8.3"          # CI chỉ cần sửa dòng này
replicaCount: 6
resources:
  requests: { cpu: 500m, memory: 512Mi }
  limits:   { memory: 1Gi }
autoscaling: { enabled: true, minReplicas: 6, maxReplicas: 20, targetCPUUtilizationPercentage: 70 }
```

```yaml
# gitops-repo/argocd/order-service-prod.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: order-service-prod
  namespace: argocd
spec:
  project: shop
  source:
    repoURL: https://git.example.com/platform/gitops-repo.git
    path: charts/order-service
    targetRevision: main
    helm:
      valueFiles: [../../apps/order-service/values-prod.yaml]
  destination:
    server: https://kubernetes.default.svc
    namespace: shop-prod
  syncPolicy:
    automated:
      prune: true        # resource bị xóa khỏi Git → xóa khỏi cluster
      selfHeal: true     # ai sửa tay trên cluster → tự đưa về đúng Git
    syncOptions: [CreateNamespace=true]
```

### 7.3. Ví dụ: Canary deployment as code (Argo Rollouts)

Chiến lược rollout cũng là code, không phải thao tác tay. Xem lý thuyết canary ở [deployment/26](../deployment/26-canary-deployment.md).

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata: { name: order-service }
spec:
  replicas: 6
  strategy:
    canary:
      steps:
        - setWeight: 10            # 10% traffic sang bản mới
        - pause: { duration: 5m }
        - analysis:                # tự kiểm tra metric, xấu thì TỰ ROLLBACK
            templates: [{ templateName: success-rate }]
        - setWeight: 50
        - pause: { duration: 10m }
        - setWeight: 100
  # selector, template (pod spec) … giống Deployment
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata: { name: success-rate }
spec:
  metrics:
    - name: success-rate
      interval: 1m
      failureLimit: 2
      successCondition: result[0] >= 0.99
      provider:
        prometheus:
          address: http://prometheus.monitoring:9090
          query: |
            sum(rate(http_requests_total{app="order-service",status!~"5.."}[2m]))
            / sum(rate(http_requests_total{app="order-service"}[2m]))
```

### 7.4. Use cases

- Quản lý **hàng chục đến hàng trăm microservice** trên nhiều cluster/môi trường từ một repo GitOps.
- **Progressive delivery**: canary/blue-green với tự động phân tích metric và rollback. Xem [deployment/25–29](../deployment/25-rolling-update-strategy.md).
- **Audit/compliance**: "ai deploy version nào lên prod lúc nào" nằm trong `git log`.
- **Disaster recovery cluster**: cluster mới trỏ Argo CD vào repo là toàn bộ app tự được dựng lại.
- **Multi-cluster / edge**: ApplicationSet (Argo CD) sinh app cho N cluster từ một template.

### 7.5. Công cụ

| Công cụ | Vai trò |
|---|---|
| **Kubernetes manifests** | Ngôn ngữ chung của deploy-as-code trên K8s. Xem [deployment/21–24](../deployment/21-kubernetes-capabilities-overview.md) |
| **Helm** | Package/template manifest; chart repository (OCI) |
| **Kustomize** | Overlay theo môi trường, không template |
| **Argo CD** | GitOps controller có UI mạnh, ApplicationSet, multi-cluster. Dự án CNCF **graduated** |
| **Flux** | GitOps controller nhẹ, thiên về CLI/CRD. CNCF **graduated** |
| **Argo Rollouts / Flagger** | Progressive delivery: canary, blue-green, phân tích metric |
| **Spinnaker, Harness, Octopus Deploy** | Nền tảng CD lớn; hỗ trợ cả VM lẫn K8s, pipeline deploy phức tạp |
| **AWS CodeDeploy, Azure Deployment Environments, Cloud Deploy (GCP)** | CD managed của từng cloud |
| **Docker Compose** | Deploy-as-code cấp nhỏ (1 host) |

---

## 8. Policy as Code và Compliance as Code

### 8.1. Bản chất

Viết **quy tắc** (bảo mật, chi phí, tuân thủ, best practice) thành code để **máy tự kiểm tra**, thay vì checklist Word kèm người review bằng mắt. Ví dụ quy tắc:
- "Không được tạo S3 bucket public."
- "Mọi container phải có resource limit."
- "Chỉ được pull image từ registry nội bộ."
- "DB prod phải bật mã hóa."

Policy được kiểm tra ở **nhiều điểm**:

![Các điểm kiểm tra Policy as Code](images/07-policy-shift-left.png)

<sub>Nguồn Mermaid: [images/07-policy-shift-left.mmd](images/07-policy-shift-left.mmd)</sub>

### 8.2. Ví dụ: OPA/Rego kiểm tra Terraform plan

```rego
# policy/s3.rego: chạy bằng: conftest test tfplan.json -p policy/
package main

import rego.v1

deny contains msg if {
  some rc in input.resource_changes
  rc.type == "aws_s3_bucket_public_access_block"
  rc.change.after.block_public_acls == false
  msg := sprintf("%s: không được tắt chặn public ACL trên S3", [rc.address])
}

deny contains msg if {
  some rc in input.resource_changes
  rc.type == "aws_instance"
  not rc.change.after.tags.Owner
  msg := sprintf("%s: thiếu tag Owner (bắt buộc cho cost allocation)", [rc.address])
}
```

```bash
terraform plan -out tfplan.bin && terraform show -json tfplan.bin > tfplan.json
conftest test tfplan.json -p policy/      # vi phạm → exit code ≠ 0 → CI fail, PR không merge được
```

### 8.3. Ví dụ: Kyverno chặn ngay tại Kubernetes

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata: { name: require-limits-and-trusted-registry }
spec:
  rules:
    - name: require-memory-limit
      match: { any: [{ resources: { kinds: [Pod] } }] }
      validate:
        failureAction: Enforce     # Kyverno ≥ 1.13: đặt theo từng rule
        message: "Container phải khai báo resources.limits.memory"
        pattern:
          spec:
            containers:
              - resources: { limits: { memory: "?*" } }
    - name: trusted-registry-only
      match: { any: [{ resources: { kinds: [Pod] } }] }
      validate:
        failureAction: Enforce
        message: "Chỉ được dùng image từ registry.example.com"
        pattern:
          spec:
            containers:
              - image: "registry.example.com/*"
```

### 8.4. Use cases

- **Guardrail cho self-service**: dev được tự tạo hạ tầng, nhưng policy chặn cấu hình nguy hiểm.
- **Compliance** (PCI-DSS, ISO 27001, quy định ngành tài chính/bảo hiểm): chứng minh **tự động và liên tục**, thay vì audit thủ công mỗi năm.
- **Kiểm soát chi phí**: cấm loại instance quá lớn ở dev; bắt buộc tag cost center.
- **Authorization trong ứng dụng**: tách logic phân quyền khỏi code nghiệp vụ (OPA, Cedar, OpenFGA).

### 8.5. Công cụ

| Công cụ | Phạm vi |
|---|---|
| **OPA (Open Policy Agent) / Rego** | Engine policy đa dụng, CNCF graduated. Dùng cho K8s, Terraform, API authz… |
| **Conftest** | Chạy policy Rego trên file cấu hình (YAML, JSON, HCL, Dockerfile…) |
| **OPA Gatekeeper** | Admission controller K8s dùng Rego |
| **Kyverno** | Policy K8s viết bằng **YAML** (dễ hơn Rego); validate, mutate, generate, verify image signature |
| **HashiCorp Sentinel** | Policy cho HCP Terraform/Vault/Consul (thương mại) |
| **Checkov, Trivy (đã gộp tfsec), KICS, Terrascan** | Quét IaC tìm misconfiguration với bộ rule dựng sẵn |
| **AWS Config, Azure Policy, GCP Organization Policy** | Policy runtime của từng cloud |
| **Cloud Custodian** | Viết rule YAML để quét và tự xử lý tài nguyên cloud (CNCF) |
| **Chef InSpec, OpenSCAP** | Compliance as Code ở mức OS (CIS Benchmark) |
| **Cedar (AWS), OpenFGA** | Policy/authorization as code cho ứng dụng |

---

## 9. Security as Code và Secrets as Code

### 9.1. Security as Code (DevSecOps)

Đưa **các kiểm tra bảo mật vào pipeline dưới dạng code**, để mọi thay đổi tự động được kiểm tra:

| Loại kiểm tra | Bắt lỗi gì | Công cụ |
|---|---|---|
| **SAST** | Lỗi bảo mật trong source code (SQL injection, XSS…). Xem [security/35–37](../security/35-sql-injection.md) | Semgrep, CodeQL, SonarQube |
| **SCA** | Thư viện bên thứ ba có CVE | Dependabot, Renovate, Snyk, OWASP Dependency-Check, Trivy |
| **Secret scanning** | Lỡ commit password/API key | gitleaks, TruffleHog, GitHub secret scanning + push protection |
| **IaC scanning** | Cấu hình hạ tầng không an toàn | Checkov, Trivy, KICS |
| **Container scanning** | CVE trong image | Trivy, Grype, Docker Scout |
| **DAST** | Lỗi khi ứng dụng đang chạy | OWASP ZAP |
| **Supply chain** | Image/artifact bị giả mạo | Sigstore **cosign** (ký image), SBOM (Syft, CycloneDX/SPDX), SLSA provenance |

### 9.2. Secrets as Code: nguyên tắc quan trọng nhất

> ⚠️ **"Secrets as Code" KHÔNG có nghĩa là commit mật khẩu/API key vào Git.**
> Nó có nghĩa là commit **tham chiếu** tới secret (secret nằm ở đâu, ai được đọc) hoặc secret **đã được mã hóa**. Giá trị thật nằm trong secret manager.

![Secrets as Code: sai và đúng](images/08-secrets-as-code.png)

<sub>Nguồn Mermaid: [images/08-secrets-as-code.mmd](images/08-secrets-as-code.mmd)</sub>

Ví dụ External Secrets Operator:

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata: { name: order-db-credentials, namespace: shop-prod }
spec:
  refreshInterval: 1h                     # tự cập nhật khi secret được rotate
  secretStoreRef: { name: aws-secrets-manager, kind: ClusterSecretStore }
  target: { name: order-db-credentials }  # tên K8s Secret sẽ được tạo
  data:
    - secretKey: password
      remoteRef: { key: prod/order-db, property: password }   # chỉ là ĐƯỜNG DẪN, không phải giá trị
```

Các cách phổ biến:

| Cách | Mô tả |
|---|---|
| **Secret manager + reference** | HashiCorp **Vault** / OpenBao, AWS Secrets Manager, Azure Key Vault, GCP Secret Manager, kết hợp External Secrets Operator hoặc CSI Secret Store driver |
| **Mã hóa rồi commit** | **SOPS** (mã hóa giá trị trong YAML/JSON bằng KMS/age), **Sealed Secrets** (chỉ controller trong cluster giải mã được) |
| **Không có secret tĩnh** | **OIDC / workload identity**: CI và pod đổi token danh tính lấy credential tạm thời. Đây là hướng tốt nhất hiện nay |
| **Dynamic secrets** | Vault cấp user DB **tạm thời**, tự hết hạn sau vài giờ |

---

## 10. Database / Schema as Code

### 10.1. Bản chất

Cấu trúc database (bảng, cột, index, constraint) và **mọi thay đổi** của nó được mô tả bằng file trong Git, áp dụng tự động theo thứ tự. Mục tiêu là **không ai chạy `ALTER TABLE` tay trên prod**. Có hai trường phái:

| | **Versioned migrations** (imperative) | **Declarative schema** |
|---|---|---|
| Cách làm | Viết từng script thay đổi: `V1`, `V2`, `V3`… | Viết **schema mong muốn**; công cụ tự tính diff và sinh migration |
| Công cụ | Flyway, Liquibase, Alembic, Rails/Django/EF Core migrations | **Atlas**, Prisma Migrate (lai), SQL Server Data Tools (dacpac), Skeema |

### 10.2. Ví dụ: Flyway (hỗ trợ Oracle, PostgreSQL, MySQL, SQL Server…)

```
db/migration/
├── V1__create_orders.sql
├── V2__add_status_to_orders.sql
└── V3__index_orders_customer.sql
```

```sql
-- V2__add_status_to_orders.sql
ALTER TABLE orders ADD (status VARCHAR2(20) DEFAULT 'NEW' NOT NULL);
```

```bash
flyway -url=jdbc:oracle:thin:@//db-host:1521/ORCLPDB -user=$DB_USER info      # xem đã chạy tới V mấy
flyway -url=... migrate     # chỉ chạy các version CHƯA chạy, ghi lịch sử vào bảng flyway_schema_history
```

Flyway ghi checksum từng file đã chạy. Nếu ai **sửa lại file cũ** đã chạy trên prod, lệnh `validate` sẽ báo lỗi. Đây là cơ chế bảo vệ lịch sử của schema.

### 10.3. Ví dụ: Atlas (declarative)

```hcl
# schema.hcl: mô tả trạng thái MONG MUỐN
table "orders" {
  schema = schema.app
  column "id"          { type = bigint }
  column "customer_id" { type = bigint }
  column "status" {
    type    = varchar(20)
    default = "NEW"
  }
  primary_key { columns = [column.id] }
  index "idx_orders_customer" { columns = [column.customer_id] }
}
```

```bash
atlas schema apply --url "postgres://..." --to file://schema.hcl --dry-run   # in ra SQL sẽ chạy để review
```

### 10.4. Use cases và lưu ý

- Schema của dev/test/prod **luôn đồng bộ** với version ứng dụng.
- Migration chạy **trong pipeline** trước khi deploy app, hoặc dưới dạng init job hay Helm hook.
- **Zero-downtime**: dùng pattern **expand/contract**: thêm cột mới → app ghi cả hai → backfill → app chỉ đọc cột mới → xóa cột cũ ở release sau. Không đổi tên hay xóa cột trong cùng release với code dùng nó.
- Script có **DML/DDL lên prod** vẫn phải qua review kỹ. Với dữ liệu lớn, chạy `SELECT COUNT(*)` để ước lượng số dòng bị tác động và có kế hoạch rollback **trước khi** merge.

---

## 11. Observability / Monitoring as Code

### 11.1. Bản chất

Rule cảnh báo, dashboard, SLO, cấu hình thu thập log/metric/trace đều nằm trong Git. Nhờ vậy service mới **tự động có sẵn monitoring chuẩn**, và dashboard không bị ai đó "lỡ tay xóa" mất vĩnh viễn.

### 11.2. Ví dụ: Prometheus alert rule (Prometheus Operator)

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata: { name: order-service-alerts, namespace: monitoring }
spec:
  groups:
    - name: order-service
      rules:
        - alert: OrderServiceHighErrorRate
          expr: |
            sum(rate(http_requests_total{app="order-service",status=~"5.."}[5m]))
            / sum(rate(http_requests_total{app="order-service"}[5m])) > 0.02
          for: 10m
          labels: { severity: page, team: order }
          annotations:
            summary: "order-service lỗi 5xx > 2% trong 10 phút"
            runbook_url: https://wiki.example.com/runbooks/order-service-5xx
```

### 11.3. Ví dụ: SLO as code (OpenSLO), có thể sinh alert tự động bằng Sloth/Pyrra

```yaml
apiVersion: openslo/v1
kind: SLO
metadata: { name: order-api-availability }
spec:
  service: order-service
  indicator:
    metadata: { name: order-success-ratio }
    spec:
      ratioMetric:
        good:  { metricSource: { type: Prometheus, spec: { query: 'sum(rate(http_requests_total{app="order-service",status!~"5.."}[{{.window}}]))' } } }
        total: { metricSource: { type: Prometheus, spec: { query: 'sum(rate(http_requests_total{app="order-service"}[{{.window}}]))' } } }
  timeWindow: [{ duration: 28d, isRolling: true }]
  objectives: [{ target: 0.999 }]      # 99.9% → error budget ~40 phút / 28 ngày
```

### 11.4. Công cụ

- **Metric/alert**: Prometheus rules, Alertmanager config, Thanos/Mimir rules.
- **Dashboard as code**: Grafana JSON trong Git qua provisioning, **Grafonnet** (Jsonnet), **Grafana Foundation SDK** (Go/TS/Python…), Grizzly, **Grafana Terraform provider**.
- **SaaS**: Datadog, New Relic, Dynatrace đều có Terraform provider cho monitor/dashboard.
- **Thu thập dữ liệu**: OpenTelemetry Collector config, Fluent Bit/Logstash pipeline. Xem [technology-stack/43](../technology-stack/43-logstash-architecture.md), [45](../technology-stack/45-fluentd.md).
- **SLO**: OpenSLO, Sloth, Pyrra, Google Cloud SLO qua Terraform.

---

## 12. Docs as Code và Diagrams as Code

### 12.1. Bản chất

Tài liệu được viết bằng **Markdown/AsciiDoc**, nằm **cùng repo** với code, review qua PR và **build tự động** thành website. Sơ đồ kiến trúc được **viết bằng text** rồi render thành hình, thay vì vẽ bằng Visio/draw.io. Nhờ vậy diff được, review được, và ít bị lỗi thời. Chính repo ghi chú này là một ví dụ docs-as-code.

### 12.2. Ví dụ: Mermaid (GitHub/GitLab render trực tiếp)

```mermaid
flowchart LR
  Dev -->|PR| AppRepo
  AppRepo -->|CI build| Registry[(Image registry)]
  AppRepo -->|CI bump tag| GitOpsRepo
  GitOpsRepo -->|pull| ArgoCD
  ArgoCD -->|sync| K8s[Kubernetes]
```

Ảnh render từ đoạn Mermaid trên (bằng `mmdc`):

![Ví dụ Mermaid đã render](images/11-docs-as-code-mermaid-example.png)

### 12.3. Ví dụ: C4 model với Structurizr DSL

```
workspace {
  model {
    customer = person "Khách hàng"
    shop = softwareSystem "Shop" {
      web   = container "Web App" "React"
      api   = container "Order API" "Spring Boot"
      db    = container "Order DB" "Oracle" "Database"
    }
    customer -> web "Đặt hàng"
    web -> api "REST/JSON"
    api -> db "JDBC"
  }
  views { container shop { include * autolayout lr } }
}
```

### 12.4. Công cụ

- **Site tài liệu**: MkDocs (Material), Docusaurus, Antora, Sphinx, **Backstage TechDocs** (developer portal).
- **Sơ đồ**: **Mermaid**, PlantUML, **Structurizr** (C4), D2, Diagrams (Python, vẽ kiến trúc cloud), Kroki (render nhiều định dạng).
- **Quyết định kiến trúc**: **ADR** (Architecture Decision Record) dạng Markdown, đánh số trong `docs/adr/`.
- **API docs**: OpenAPI/AsyncAPI spec trong repo, sinh tài liệu và client/server stub.

---

## 13. Các "as Code" khác

| Khái niệm | Bản chất | Ví dụ công cụ |
|---|---|---|
| **Network as Code** | Cấu hình switch/router/firewall/load balancer bằng code; kiểm tra bằng mô phỏng trước khi áp dụng | Ansible network modules, Terraform provider (Cisco, Palo Alto, F5, Fortinet), **NetBox** (source of truth), Nornir, **Batfish** (phân tích cấu hình mạng) |
| **Test as Code** | Kịch bản test (kể cả load test, E2E) là code trong repo | JUnit/pytest, **Testcontainers**, Playwright, **k6**, Gatling |
| **Chaos as Code** | Thí nghiệm "phá hệ thống có kiểm soát" mô tả bằng file | **Chaos Mesh**, **LitmusChaos**, AWS Fault Injection Service, Gremlin. Liên quan [reliability](../reliability/) |
| **API as Code / Contract as Code** | Định nghĩa API (OpenAPI, protobuf) là nguồn sự thật, sinh code và kiểm tra breaking change | OpenAPI Generator, Buf (protobuf), Spectral (lint), Pact (contract test) |
| **Cost as Code (FinOps)** | Ước lượng chi phí của thay đổi hạ tầng ngay trong PR | **Infracost**, OpenCost |
| **Identity / Access as Code** | User, group, role, quyền được quản lý trong Git | Terraform provider (Okta, Entra ID, AWS IAM Identity Center, Keycloak), GitHub Teams qua Terraform |
| **Data pipeline as Code** | DAG xử lý dữ liệu là code | **Apache Airflow**, Dagster, Prefect, **dbt** (SQL transformations as code) |
| **ML / Model as Code (MLOps)** | Pipeline huấn luyện, cấu hình model, dataset version trong Git | Kubeflow Pipelines, MLflow, DVC |
| **Platform as Code** | Team platform cung cấp "sản phẩm hạ tầng" qua API khai báo | **Backstage** (software templates), **Crossplane** Compositions, Kratix, Score (workload spec độc lập nền tảng) |

> **Everything as Code** là tên gọi chung cho xu hướng đưa **mọi thứ có thể** vào Git và áp dụng tự động. Mục tiêu cuối cùng: **toàn bộ hệ thống tái tạo được từ repo**, và **production không có thay đổi nào không đi qua Git**.

---

## 14. Ví dụ end-to-end: một repo áp dụng "Everything as Code"

### 14.1. Cấu trúc repo (thường tách 2–3 repo trong thực tế)

```
shop-platform/
├── app/                                   # ── code ứng dụng
│   ├── src/ …
│   ├── Dockerfile                         # Image as Code
│   └── db/migration/V1__… V2__…           # Schema as Code (Flyway)
├── .github/workflows/
│   ├── ci.yml                             # Pipeline as Code: test, scan, build, push image
│   └── infra.yml                          # Pipeline cho IaC: plan trên PR, apply khi merge
├── infra/                                 # ── Infrastructure as Code
│   ├── modules/{vpc,eks,rds}/
│   └── envs/{dev,staging,prod}/main.tf
├── deploy/                                # ── Deployment as Code (repo GitOps)
│   ├── charts/order-service/
│   ├── apps/order-service/values-{dev,staging,prod}.yaml
│   └── argocd/*.yaml
├── policy/                                # ── Policy as Code
│   ├── terraform/*.rego
│   └── kubernetes/*.yaml                  # Kyverno
├── secrets/                               # ── Secrets as Code (CHỈ reference hoặc đã mã hóa)
│   └── externalsecret-*.yaml
├── observability/                         # ── Monitoring as Code
│   ├── alerts/*.yaml
│   ├── dashboards/*.jsonnet
│   └── slo/*.yaml
├── docs/                                  # ── Docs as Code
│   ├── adr/0001-use-gitops.md
│   └── architecture.dsl                   # C4 / Structurizr
└── .devcontainer/devcontainer.json        # Dev Environment as Code
```

### 14.2. Luồng một thay đổi đi từ laptop đến production

![Luồng một thay đổi từ laptop đến production](images/09-end-to-end-change-flow.png)

<sub>Nguồn Mermaid: [images/09-end-to-end-change-flow.mmd](images/09-end-to-end-change-flow.mmd)</sub>

---

## 15. Best practices và anti-patterns

### 15.1. Best practices

| # | Thực hành | Lý do |
|---|---|---|
| 1 | **Remote state + locking** cho Terraform/OpenTofu (S3 + lockfile, GCS, Azure Blob, HCP Terraform) | Tránh 2 người apply cùng lúc làm hỏng state; không để state ở laptop |
| 2 | **State file là dữ liệu nhạy cảm**: mã hóa, giới hạn quyền đọc | State có thể chứa giá trị secret (password DB sinh ra, output…) |
| 3 | **Plan trước, apply đúng plan đã review** | Không có "bất ngờ" khi apply |
| 4 | **Module hóa + pin version** (module, provider, chart, action theo SHA) | Tái sử dụng; build reproducible; giảm rủi ro supply chain |
| 5 | **Chia nhỏ state/stack** theo môi trường và theo thành phần | Giảm **blast radius**: lỗi ở stack network không kéo theo stack app |
| 6 | **Không sửa tay production** ("no ClickOps"); cấp quyền ghi prod chủ yếu cho pipeline/GitOps agent | Tránh drift; giữ Git là nguồn sự thật |
| 7 | **Phát hiện drift định kỳ** (`terraform plan` theo lịch, Argo CD self-heal, AWS Config) | Biết ngay khi thực tế lệch khỏi code |
| 8 | **Test cho IaC**: `terraform validate`, `tflint`, `terraform test`, Terratest, policy test | Hạ tầng cũng có bug |
| 9 | **Secrets không bao giờ ở dạng plaintext trong Git**; ưu tiên OIDC, không dùng key tĩnh | Lịch sử Git là vĩnh viễn; rò rỉ một lần là phải rotate |
| 10 | **Môi trường giống nhau về cấu trúc**, chỉ khác tham số | "Chạy được ở staging" mới có ý nghĩa |
| 11 | **Immutable artifact**: build image một lần, promote cùng image qua các môi trường | Thứ đã test chính là thứ lên prod |
| 12 | **Code do AI sinh ra** (Terraform, YAML, policy) vẫn phải qua plan + policy + review như mọi PR | AI hay "bịa" thuộc tính, chọn mặc định kém an toàn |

### 15.2. Anti-patterns hay gặp

| Anti-pattern | Hậu quả | Cách tránh |
|---|---|---|
| "IaC một nửa": tạo bằng Terraform rồi sửa tay trên console | Lần apply sau **ghi đè** thay đổi tay hoặc báo drift khó hiểu | Mọi thay đổi qua PR; dùng `import` để đưa tài nguyên cũ vào code |
| Một state khổng lồ cho toàn công ty | Plan chậm; một lỗi ảnh hưởng tất cả; khóa state liên tục | Tách stack |
| Copy–paste 3 thư mục dev/staging/prod | Ba bản lệch nhau dần | Module + biến; Terragrunt/Kustomize overlay |
| Template Helm lồng `if/else` quá nhiều | Không ai đọc được YAML cuối cùng | Giữ chart đơn giản; render (`helm template`) để review |
| Pipeline giữ credential admin prod vĩnh viễn | Pipeline bị lộ là mất cả prod | OIDC, quyền tối thiểu, GitOps pull |
| Commit `.env`, `terraform.tfvars` chứa secret | Lộ bí mật trong lịch sử Git | `.gitignore`, pre-commit gitleaks, secret manager |
| Coi "có YAML" là xong, không test/không policy | Lỗi cấu hình lên thẳng prod | Lint + policy + plan review trong CI |

### 15.3. Lộ trình áp dụng gợi ý (cho team đang làm tay)

![Lộ trình áp dụng](images/10-adoption-roadmap.png)

<sub>Nguồn Mermaid: [images/10-adoption-roadmap.mmd](images/10-adoption-roadmap.mmd)</sub>

---

## 16. Bảng tra cứu nhanh công cụ

| Loại "as Code" | Lựa chọn phổ biến (mặc định nên cân nhắc trước) | Lựa chọn khác |
|---|---|---|
| Infrastructure | **Terraform / OpenTofu** | Pulumi, CloudFormation/CDK, Bicep, Crossplane |
| Server config | **Ansible** | Puppet, Chef, Salt |
| App config (K8s) | **Helm + Kustomize** | CUE, KCL, Jsonnet, Pkl |
| Image | **Dockerfile + BuildKit** | Buildpacks, Jib, ko, Packer (VM) |
| CI/CD pipeline | **GitHub Actions / GitLab CI** | Jenkins, Azure Pipelines, Tekton, Dagger |
| IaC pipeline | **Atlantis / HCP Terraform** | Spacelift, env0, Scalr |
| Deploy / GitOps | **Argo CD** | Flux, Spinnaker, Octopus, Harness |
| Progressive delivery | **Argo Rollouts** | Flagger |
| Policy | **OPA (Conftest/Gatekeeper)**, **Kyverno** | Sentinel, Cedar, Cloud Custodian |
| IaC scanning | **Checkov / Trivy** | KICS, Terrascan |
| Secrets | **Vault/OpenBao hoặc cloud secret manager + External Secrets** | SOPS, Sealed Secrets |
| Schema | **Flyway / Liquibase** | Atlas, Alembic, Prisma, EF Core |
| Observability | **Prometheus rules + Grafana (provisioning/Terraform)** | Datadog/New Relic Terraform, OpenSLO/Sloth |
| Docs/Diagrams | **Markdown + Mermaid**, MkDocs/Docusaurus | PlantUML, Structurizr, D2, Backstage TechDocs |
| Dev environment | **Dev Containers** | Nix/Devbox, Docker Compose, Codespaces |
| Cost | **Infracost** | OpenCost |

---

## 💡 Ý chính

- **"X as Code" có chung một bản chất**: mô tả X bằng **file văn bản** trong **Git**, **review** qua PR, **kiểm thử** và **áp dụng tự động** bằng công cụ. Đối xử với hạ tầng, cấu hình, pipeline, deploy, policy… **giống hệt source code**.
- Các thuộc tính cốt lõi: **declarative**, **idempotent**, **reproducible**, **single source of truth**, phát hiện và sửa **drift**.
- Mỗi loại trả lời một câu hỏi khác nhau:
  - **Infrastructure**: hạ tầng gồm gì (Terraform/OpenTofu, Pulumi, CDK).
  - **Configuration**: cấu hình server/app ra sao (Ansible, Helm, Kustomize).
  - **Image**: artifact build từ đâu (Dockerfile, Packer).
  - **Pipeline**: các bước từ commit đến prod (GitHub Actions, GitLab CI, Jenkinsfile).
  - **Deployment/GitOps**: app chạy và rollout thế nào (K8s YAML, Argo CD, Flux, Argo Rollouts).
  - **Policy**: điều gì được phép (OPA, Kyverno, Checkov).
  - **Secrets**: bí mật lấy từ đâu, **không bao giờ là giá trị plaintext** (Vault, External Secrets, SOPS).
  - **Schema**: DB thay đổi ra sao (Flyway, Liquibase, Atlas).
  - **Observability**: đo gì, cảnh báo khi nào (PrometheusRule, Grafana, OpenSLO).
  - **Docs/Diagrams**: thiết kế ra sao (Markdown, Mermaid, C4).
- **GitOps** = Deployment as Code + **pull model** + **liên tục reconcile**. Rollback chỉ là `git revert`.
- **Push và Pull**, **Mutable và Immutable** là hai trục lựa chọn quan trọng. Xu hướng hiện nay là immutable artifact + GitOps pull.
- Thị trường cuối 2026:
  - Terraform (BSL, thuộc IBM) và **OpenTofu** (mã nguồn mở, Linux Foundation) song song tồn tại.
  - Argo CD và Flux là chuẩn GitOps trên K8s.
  - OPA và Kyverno dẫn đầu policy.
  - Xu hướng: **OIDC thay secret tĩnh**, **supply chain security** (SBOM, cosign), **platform engineering** (Backstage, Crossplane), và IaC do **AI hỗ trợ sinh**, vẫn phải qua plan/policy/review.
- Áp dụng **từng bước**: bắt đầu từ pipeline và docs, rồi đến image và schema, IaC, GitOps, policy, cuối cùng là observability. Mục tiêu cuối: **mọi thay đổi production đều đi qua Git**.
