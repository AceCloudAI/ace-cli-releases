# AceCloud CLI (`ace`)

Command-line tool to manage your AceCloud infrastructure — instances, volumes, VPCs, load balancers, Kubernetes clusters, container deployments, registries, and more.

## Installation

### Quick Install (Linux / macOS)

```bash
curl -fsSL https://raw.githubusercontent.com/AceCloudAI/ace-cli-releases/main/install.sh | bash
```

### Manual Download

Download the binary for your platform from [Releases](https://github.com/AceCloudAI/ace-cli-releases/releases/latest):

| Platform              | Binary               | Download                                                                                            |
|-----------------------|----------------------|-----------------------------------------------------------------------------------------------------|
| Linux (amd64)         | `ace-linux-amd64`    | [Download](https://github.com/AceCloudAI/ace-cli-releases/releases/latest/download/ace-linux-amd64) |
| Linux (arm64)         | `ace-linux-arm64`    | [Download](https://github.com/AceCloudAI/ace-cli-releases/releases/latest/download/ace-linux-arm64) |
| macOS (Apple Silicon) | `ace-darwin-arm64`   | [Download](https://github.com/AceCloudAI/ace-cli-releases/releases/latest/download/ace-darwin-arm64)|
| macOS (Intel)         | `ace-darwin-amd64`   | [Download](https://github.com/AceCloudAI/ace-cli-releases/releases/latest/download/ace-darwin-amd64)|

These links always resolve to the current release. To pin a version, replace
`latest/download` with `download/vX.Y.Z`.

```bash
# Example: macOS Apple Silicon
curl -L https://github.com/AceCloudAI/ace-cli-releases/releases/latest/download/ace-darwin-arm64 -o /usr/local/bin/ace
chmod +x /usr/local/bin/ace
ace --version
```

### Verifying a download

Each release publishes `checksums.txt`:

```bash
curl -LO https://github.com/AceCloudAI/ace-cli-releases/releases/latest/download/checksums.txt
shasum -a 256 -c checksums.txt --ignore-missing
```

### Self-Update

```bash
ace update          # Download and install latest version
ace update --check  # Only check, don't install
```

### Upgrading from 1.x

2.0.0 changes how you sign in and removes a few commands. After `ace update`:

| 1.x | 2.0.0 |
|---|---|
| `ace auth login --email … --password …` | `ace auth login --key <key-id>.<key-secret> --service-name <name>` |
| `ace auth login-token --token …` | removed; log in with an API key |
| `ace auth login-api-key --key-id … --secret …` | `ace auth login --key <key-id>.<key-secret> --service-name <name>` |
| `ACE_TOKEN` | `ACE_API_KEY` + `ACE_API_KEY_SERVICE_NAME` |
| `ace api-key create`, `ace api-key revive` | removed; create keys in the AceCloud portal |
| `ace key-pair create --name k` | `ace key-pair create --name k --private-key-file ~/.ssh/k` |
| `ace registry credentials` | removed |
| `ace registry repo …`, `ace registry artifact …`, `ace registry status`, `ace registry push-commands` | still work but are deprecated; use `ace registry <verb> <resource>` (see [Container Registry](#container-registry-craas)) |

Create an API key in the AceCloud portal before you log in. Note the service name you register with the key: it is required and is not part of the key.

---

## Quick Start

```bash
# 1. Log in with an API key from the AceCloud portal
ace auth login --key <key-id>.<key-secret> --service-name <service-name>
#    or run `ace auth login` (or `ace init`) to be prompted

# 2. Verify
ace auth me
ace config show

# 3. Start using
ace instance list
ace flavor list
ace get-all          # Show all resources in the project
```

---

## Global Flags

Every command supports these flags:

| Flag                    | Description                                          |
|-------------------------|------------------------------------------------------|
| `-o, --output <format>` | Output format: `table` (default), `json`, `yaml`    |
| `-v, --verbose`         | Show full API responses                              |
| `--project <id>`        | Override project ID for this command                 |
| `--region <name>`       | Override region for this command                     |
| `-h, --help`            | Help for any command                                 |

### Environment Variables

| Variable                   | Description                                                   |
|----------------------------|---------------------------------------------------------------|
| `ACE_API_KEY`              | Full API key (`<key-id>.<key-secret>`)                        |
| `ACE_API_KEY_ID`, `ACE_API_KEY_SECRET` | The key as two parts (used when `ACE_API_KEY` is unset) |
| `ACE_API_KEY_SERVICE_NAME` | Service name registered with the API key                      |
| `ACE_PROJECT_ID`           | Project ID                                                    |
| `ACE_REGION`               | Region                                                        |
| `ACE_VERBOSE`              | Set to `1` for verbose output                                 |

**Precedence:** CLI flag > Environment variable > Config file

---

## Authentication

```bash
# Log in with an API key (scripts: pass both flags)
ace auth login --key <key-id>.<key-secret> --service-name <service-name>

# Log in interactively (prompts for the key, then project and region)
ace auth login

# View current user
ace auth me

# Account status
ace auth status

# List projects
ace auth projects

# Logout
ace auth logout
```

### API Keys

API keys are created in the AceCloud portal. The CLI manages existing keys:

```bash
ace api-key list
ace api-key get <key-id>
ace api-key update <key-id> --name new-name --description "CI key"
ace api-key disable <key-id>
ace api-key enable <key-id>
ace api-key delete <key-id>
```

**Aliases:** `ace apikey`, `ace ak`

---

## Configuration

```bash
# Interactive setup (region, project, credentials)
ace configure
ace configure list                       # Secrets are masked
ace configure set region ap-south-mum-2
ace configure set api-key <key-id>.<key-secret>
ace configure set api_key_service_name <service-name>

# Show current config
ace config show

# Set values
ace config set region ap-south-noi-1
ace config set project <project-id>

# Get a value
ace config get region

# Switch project (interactive)
ace config use-project
```

---

## Compute

### Instances

```bash
# List instances
ace instance list
ace instance list -o json

# Create instance
ace instance create --name my-vm \
  --flavor C4i.medium \
  --image Ubuntu-24.04-LTS \
  --network <vpc-id> \
  --security-group <sg-id> \
  --key my-keypair \
  --boot-size 50

# With a cloud-init / user-data script
ace instance create --name web-01 --flavor C4i.medium --image Ubuntu-22.04-LTS \
  --network <vpc-id> --security-group <sg-id> --script-file ./cloud-init.yaml

# GPU flavor on monthly billing (non-interactive use must accept the GPU terms)
ace instance create --name gpu-01 --flavor <gpu-flavor> --image Ubuntu-22.04-LTS \
  --network <vpc-id> --security-group <sg-id> --billing-type monthly --accept-gpu-terms

# Get details
ace instance get <instance-id>

# Summary (total/active count)
ace instance summary

# Console URL
ace instance console <instance-id>

# Logs
ace instance logs <instance-id>
ace instance action-logs <instance-id>

# Network & security
ace instance interfaces <instance-id>
ace instance security-groups <instance-id>

# Volume management
ace instance volumes <instance-id>
ace instance attach-volume <instance-id> --volume <vol-id>
ace instance detach-volume <instance-id> --volume <vol-id>

# Power operations
ace instance start <instance-id>
ace instance stop <instance-id>
ace instance reboot <instance-id>
ace instance reboot <instance-id> --hard
ace instance suspend <instance-id>
ace instance unsuspend <instance-id>

# Lock / unlock
ace instance lock <instance-id>
ace instance unlock <instance-id>

# Resize
ace instance resize <instance-id> C4i.large
ace instance resize-confirm <instance-id>
ace instance resize-revert <instance-id>

# Snapshot & image
ace instance snapshot <instance-id> --name my-snapshot
ace instance save-image <instance-id> --name my-image

# Rebuild
ace instance rebuild <instance-id> --image Ubuntu-24.04-LTS

# Update
ace instance update <instance-id> --name new-name

# Recovery mode
ace instance recovery <instance-id> --on
ace instance recovery <instance-id> --off

# Batch operations
ace instance batch-shutoff <id1> <id2> <id3>        # Shutoff multiple
ace instance batch-shutoff <id1> <id2> --on          # Start multiple

# Delete
ace instance delete <instance-id>
```

**Aliases:** `ace i`, `ace vm`

### Spot Instances

```bash
ace spot prices                     # Current spot price per flavor
ace spot images                     # Images valid for spot creation
ace spot create --name worker-spot --flavor C4i.medium --image Ubuntu-22.04-LTS \
  --network <vpc-id> --security-group <sg-id>
ace spot list
ace spot get <instance-id>
ace spot stop <instance-id>
ace spot start <instance-id>
ace spot reboot <instance-id>
ace spot pause <instance-id>
ace spot delete <instance-id>
```

### Startup Scripts

```bash
ace script list
ace script create --name bootstrap --content $'#!/bin/bash\necho bootstrap'
ace script delete <script-id>
```

**Aliases:** `ace start-script`

### Flavors

```bash
ace flavor list                # All flavors with pricing
ace flavor list --cpu 4        # Filter by vCPUs
ace flavor list --gpu          # GPU flavors only
ace flavor get <flavor-id>
```

### Images

```bash
ace image list                  # All images
ace image list --os ubuntu      # Filter by OS
ace image list --os windows
ace image get <image-id>
ace image categories            # List image categories
ace image delete <image-id>
```

### SSH Key Pairs

```bash
ace key-pair list
ace key-pair create --name my-key --private-key-file ~/.ssh/my-key   # Generate; private key saved once (0600)
ace key-pair create --name my-key --public-key "ssh-rsa..."          # Import a key string
ace key-pair create --name my-key --public-key-file ~/.ssh/id_rsa.pub # Import from a file
ace key-pair get my-key
ace key-pair delete my-key
```

**Aliases:** `ace kp`, `ace keypair`

---

## Storage

### Volumes

```bash
ace volume types                                          # Available volume types
ace volume create --name my-vol --size 100 --type "NVMe based High IOPS Storage"
ace volume list
ace volume list --status available
ace volume get <vol-id>
ace volume extend <vol-id> --size 200                     # Extend (can't shrink)
ace volume update <vol-id> --name new-name
ace volume delete <vol-id>
```

**Aliases:** `ace vol`

### Snapshots

```bash
ace snapshot list
ace snapshot get <snapshot-id>
ace snapshot delete <snapshot-id>
```

**Aliases:** `ace snap`

---

## Networking

### VPCs

```bash
# Create VPC with subnet
ace vpc create --name my-vpc --subnet-name my-subnet --subnet-cidr 10.0.0.0/24

# With custom DNS
ace vpc create --name my-vpc --subnet-name my-sub --subnet-cidr 10.0.0.0/24 \
  --dns 8.8.8.8 --dns 8.8.4.4

# List / get
ace vpc list
ace vpc get <vpc-id>

# Add more subnets
ace vpc subnet-create --vpc <vpc-id> --name sub2 --cidr 10.0.1.0/24

# Delete
ace vpc subnet-delete <subnet-id>
ace vpc delete <vpc-id>
```

**Aliases:** `ace network`

### Routers

```bash
ace vpc router create --name my-router
ace vpc router list
ace vpc router get <router-id>

# Attach external gateway
ace vpc router set-gateway --router <router-id> --network <ext-network-id>
ace vpc router remove-gateway --router <router-id>

# Attach/detach subnets
ace vpc router add-interface --router <router-id> --subnet <subnet-id>
ace vpc router remove-interface --router <router-id> --subnet <subnet-id>
ace vpc router interfaces --router <router-id>

ace vpc router delete <router-id>
```

### Security Groups

```bash
ace security-group create --name my-sg
ace security-group list
ace security-group get <sg-id>
ace security-group update <sg-id> --name new-name --description "Updated"

# Add rules (shortcut protocols: ssh, http, https, rdp, mysql, dns)
ace sg rule-add --sg <sg-id> --protocol ssh
ace sg rule-add --sg <sg-id> --protocol http
ace sg rule-add --sg <sg-id> --protocol tcp --port 3000
ace sg rule-add --sg <sg-id> --protocol tcp --port 8000-9000
ace sg rule-add --sg <sg-id> --protocol icmp
ace sg rule-add --sg <sg-id> --direction egress --protocol any

# Delete rule / group
ace sg rule-delete <rule-id>
ace security-group delete <sg-id>
```

**Aliases:** `ace sg`

### Floating IPs

```bash
ace floating-ip create --network <ext-network-id>
ace floating-ip list
ace floating-ip associate --ip <fip-addr> --instance <instance-id>
ace floating-ip disassociate --ip <fip-addr> --instance <instance-id>
ace floating-ip delete <fip-id>
```

**Aliases:** `ace fip`

### Load Balancers

```bash
# Create (ALB or NLB)
ace lb create --name my-lb --subnet <subnet-id> --type ALB

ace lb list
ace lb get <lb-id>
ace lb update <lb-id> --name new-name
ace lb delete <lb-id> --cascade          # Delete with all listeners/pools

# Listeners
ace lb listener create --lb <lb-id> --name my-listener --protocol HTTP --port 80
ace lb listener list --lb <lb-id>        # Filter by LB
ace lb listener list                     # All listeners
ace lb listener get <listener-id>
ace lb listener update <listener-id> --tls-versions TLSv1.2,TLSv1.3 --alpn-protocols h2,http/1.1
ace lb listener delete <listener-id>

# TLS offload: upload a certificate, then attach it to an HTTPS listener
ace lb certificate create --name web-tls --private-key-file key.pem --certificate-file cert.pem
ace lb certificate list
ace lb listener create --lb <lb-id> --name https --protocol TERMINATED_HTTPS --port 443 \
  --default-certificate <certificate-id>
ace lb certificate delete <certificate-id> --yes

# L7 policies and rules (route by path, header, …)
ace lb l7-policy create --listener <listener-id> --name api --action REDIRECT_TO_POOL \
  --position 1 --redirect-pool <pool-id>
ace lb l7-policy list --listener <listener-id>
ace lb l7-rule create --policy <policy-id> --type PATH --compare-type STARTS_WITH --value /api
ace lb l7-rule list --policy <policy-id>

# Pools
ace lb pool create --listener <listener-id> --name my-pool --protocol HTTP --algorithm ROUND_ROBIN
ace lb pool list
ace lb pool get <pool-id>
ace lb pool delete <pool-id>
```

**Aliases:** `ace lb`

---

## Kubernetes

### Clusters

```bash
# Available versions
ace k8s cluster versions

# Create cluster
ace k8s cluster create --name my-cluster --version v1.32.6 \
  --flavor <flavor-id> --worker-name pool1

# With options
ace k8s cluster create --name my-cluster --version v1.32.6 \
  --flavor <flavor-id> --worker-name pool1 \
  --worker-count 3 --volume-size 100 \
  --autoscale --autoscale-min 1 --autoscale-max 5

# GPU cluster
ace k8s cluster create --name gpu-cluster --version v1.32.6 \
  --flavor <gpu-flavor-id> --worker-name gpu-pool --gpu

# List / get
ace k8s cluster list
ace k8s cluster get my-cluster
ace k8s cluster show my-cluster     # Alias for get

# Kubeconfig
ace k8s cluster kubeconfig my-cluster > ~/.kube/config

# Nodes
ace k8s cluster nodes my-cluster
ace k8s cluster nodes my-cluster --pool pool1

# Delete
ace k8s cluster delete my-cluster
```

**Aliases:** `ace k8s cl`, `ace kubernetes`

### Node Pools

```bash
ace k8s cluster nodepool list my-cluster
ace k8s cluster nodepool get pool1 --cluster my-cluster
ace k8s cluster nodepool create my-cluster --name pool2 --flavor <flavor-id>
ace k8s cluster nodepool scale <pool-id> --count 3
ace k8s cluster nodepool delete <pool-id>
```

**Aliases:** `ace k8s cluster np`

---

## Container Deployments (CaaS)

```bash
# Shared deployment
ace deployment create --name my-app --image nginx:latest \
  --cpu 0.5 --memory 512Mi \
  --external-access --port http:HTTP:80:80

# With env vars and volumes
ace deployment create --name my-app --image myapp:v1 \
  --cpu 1 --memory 1Gi --replicas 2 \
  --env DB_HOST=localhost --env DB_PORT=5432 \
  --volume data:/data:1Gi

# Dedicated deployment
ace deployment create --name my-app --type dedicated \
  --image nginx:latest --flavor <flavor-id> \
  --replicas 1 --network-cidr 10.0.0.0/16

# List / get
ace deployment list
ace deployment get <deployment-name>
ace deployment replicas <deployment-name>     # Show replicas/pods

# Scale
ace deployment update <deployment-name> --replicas 3

# Update
ace deployment update <deployment-name> --cpu 2 --memory 2Gi

# Restart / delete
ace deployment restart <deployment-name>
ace deployment delete <deployment-name>
```

**Aliases:** `ace deploy`, `ace caas`

---

## Container Registry (CRaaS)

Commands follow `ace registry <verb> <resource>`.

```bash
# Registry
ace registry create --name team-registry
ace registry list                              # Registry info
ace registry get team-registry                 # Registry and its repositories
ace registry list push-commands                # Docker / Helm push instructions
ace registry get settings
ace registry update settings --auto-scan true
ace registry delete team-registry --yes

# Repositories and artifacts
ace registry list repositories
ace registry delete repositories <repository>
ace registry list artifacts <repository>
ace registry get artifacts <repository> <tag-or-digest>
ace registry delete artifacts <repository> <digest>

# Tags
ace registry list tags <repository> <digest>
ace registry create tags <repository> <digest> stable
ace registry delete tags <repository> <digest> stable

# Vulnerability scans
ace registry scan vulnerabilities <repository> <digest>
ace registry list vulnerabilities <repository> <digest>
ace registry stop-scan vulnerabilities <repository> <digest>

# Rules and replication
ace registry list immutability-rules
ace registry list replication-rules
ace registry list source-registries
```

Run `ace registry <verb> <resource> --help` for the flags of each resource (immutability rules, replication rules, source registries).

The 1.x spellings (`registry repo …`, `registry artifact …`, `registry status`, `registry push-commands`) still work but print a deprecation notice.

**Aliases:** `ace reg`, `ace craas`

---

## Autoscaling

Templates describe the instances, deployments run them, and scheduled actions scale them on a timetable.

```bash
# Templates
ace autoscaling list templates
ace autoscaling get templates <template-id>
ace autoscaling create templates --name web --type linux --image-id <image-uuid> \
  --flavor-id <flavor-uuid> --network-id <network-uuid> --subnet-id <subnet-uuid> \
  --security-groups <security-group-uuid> --volume-type <volume-type> --volume-size 20
ace autoscaling restore templates <template-id> version 2

# Deployments
ace autoscaling list deployments
ace autoscaling get deployments <deployment-id>
ace autoscaling get deployments <deployment-id> events --status failed
ace autoscaling get deployments <deployment-id> events --export ./exports
ace autoscaling get deployments <deployment-id> insights
ace autoscaling scale-out deployments <deployment-id> --yes
ace autoscaling scale-in deployments <deployment-id> --yes

# Scheduled actions
ace autoscaling list scheduled-actions deployments <deployment-id>
ace autoscaling list scheduled-actions timezones
ace autoscaling pause scheduled-actions deployments <deployment-id> action-id <action-id> --yes
```

Each verb also covers `create`, `update` and `delete`; run `ace autoscaling <verb> <resource> --help` for flags.

**Aliases:** `ace auto-scaling`

---

## Monitoring & Pricing

### Quotas

```bash
ace quota all          # All quotas
ace quota compute      # vCPUs, RAM, instances, key pairs
ace quota storage      # Volumes, GB, snapshots
ace quota network      # IPs, ports, networks, routers, SGs
```

### Pricing

```bash
ace pricing            # View all resource pricing
```

### Resource Overview

```bash
ace get-all            # List all resources in the project
```

**Aliases:** `ace all`, `ace status`

---

## Command Reference

### Full Command Tree

```
ace
├── auth
│   ├── login              Log in with an API key
│   ├── logout             Log out and clear stored credentials
│   ├── me                 Current user info
│   ├── projects           List projects
│   └── status             Account status
├── api-key (apikey, ak)
│   └── list, get, update, enable, disable, delete
├── configure              Interactive setup (region, project, credentials)
│   └── list, get, set
├── config
│   └── show, get, set, use-project
├── init                   Interactive setup wizard
├── instance (i, vm)
│   ├── list, get, create, delete, update, summary
│   ├── start, stop, reboot, suspend, unsuspend
│   ├── lock, unlock, recovery, batch-shutoff
│   ├── resize, resize-confirm, resize-revert
│   ├── rebuild, snapshot, save-image
│   ├── console, logs, action-logs
│   ├── interfaces, security-groups, volumes
│   ├── attach-volume, detach-volume
│   └── attach-interface, detach-interface
├── spot
│   ├── list, get, create, update, delete
│   ├── start, stop, reboot, pause
│   └── prices, images
├── script (start-script)
│   └── list, create, delete
├── flavor
│   └── list, get
├── image
│   └── list, get, delete, categories
├── key-pair (kp, keypair)
│   └── list, get, create, delete
├── volume (vol)
│   ├── list, get, create, update, delete
│   └── extend, types
├── snapshot (snap)
│   └── list, get, delete
├── vpc (network)
│   ├── list, get, create, update, delete
│   ├── subnet-create, subnet-delete
│   └── router
│       ├── list, get, create, delete
│       ├── set-gateway, remove-gateway
│       └── add-interface, remove-interface, interfaces
├── security-group (sg)
│   ├── list, get, create, update, delete
│   └── rule-add, rule-delete
├── floating-ip (fip)
│   ├── list, get, create, delete
│   └── associate, disassociate
├── load-balancer (lb)
│   ├── list, get, create, update, delete
│   ├── listener      list, get, create, update, delete
│   ├── pool          list, get, create, delete
│   ├── certificate   list, get, create, delete
│   ├── l7-policy     list, get, create, update, delete
│   └── l7-rule       list, get, create, update, delete
├── k8s (kubernetes)
│   └── cluster (cl)
│       ├── list, get, create, delete
│       ├── versions, kubeconfig, nodes
│       └── nodepool (np)   list, get, create, delete, scale
├── deployment (deploy, caas)
│   ├── list, get, create, update, delete
│   └── replicas, restart
├── autoscaling (auto-scaling)
│   ├── list | get | create | update | delete   templates, deployments, scheduled-actions
│   ├── restore                                 templates
│   ├── scale-in | scale-out                    deployments
│   └── pause | resume | execute                scheduled-actions
├── registry (reg, craas)
│   ├── list      repositories, artifacts, tags, vulnerabilities, push-commands,
│   │             immutability-rules, replication-rules, source-registries
│   ├── get       artifacts, settings, immutability-rules, replication-rules, source-registries
│   ├── create    tags, immutability-rules, replication-rules, source-registries
│   ├── update    settings, immutability-rules, replication-rules, source-registries
│   ├── delete    repositories, artifacts, tags, immutability-rules, replication-rules, source-registries
│   ├── scan | stop-scan     vulnerabilities
│   ├── enable | disable     immutability-rules
│   ├── execute | stop       replication-rules
│   └── ping                 source-registries
├── pricing
├── quota
│   └── all, compute, storage, network
├── get-all (all, status)
└── update
```

---

## License

Proprietary - AceCloud AI
