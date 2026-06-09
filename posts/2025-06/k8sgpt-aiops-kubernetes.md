---
title: "K8sGPT: I Let AI Debug My Kubernetes Cluster for a Week — Here's What Happened"
slug: "k8sgpt-ai-kubernetes-debugging-2025"
author: "clouddevopshub"
author_name: "Vikas Sharma"
date: "2025-06-09"
tags: ["kubernetes", "ai-for-devops", "aiops", "k8sgpt", "devops"]
difficulty: "intermediate"
read_time: "10 min"
excerpt: "K8sGPT turned a 45-minute Kubernetes debugging session into 3 minutes. Here's the complete setup guide and the real results from running it in production for a week."
---

# K8sGPT: I Let AI Debug My Kubernetes Cluster for a Week — Here's What Happened

It was 2 AM. Production alert. A pod in `CrashLoopBackOff`. The `--previous` logs showed a wall of Java stack trace with no obvious root cause. My brain was not firing at 100%.

I ran `k8sgpt analyse --explain` instead of starting from scratch.

In 30 seconds, it told me: *"The JVM heap size in the environment variable JAVA_OPTS is set to -Xmx4g but the container memory limit is 2Gi. The JVM will be OOMKilled immediately on startup. Increase the memory limit to at least 5Gi or reduce -Xmx to 1g."*

Correct. Fixed in 2 minutes.

This is what K8sGPT does. This is why every platform engineer should know it.

---

## What You'll Learn

- What K8sGPT is and how it actually works under the hood
- Complete installation and configuration guide
- Running it in CLI mode for incident response
- Deploying it as an operator for continuous cluster health monitoring
- Integration with Slack for real-time AI-powered alerts
- 7 days of real results from my production cluster

---

## What K8sGPT Is (And Is Not)

K8sGPT is an **open-source CLI and Kubernetes operator** (CNCF Sandbox project) that:
1. Analyses your cluster for problems using built-in pattern detection
2. Extracts relevant context (logs snippets, events, pod specs)
3. Sends that context to an AI model (your choice)
4. Returns plain English diagnosis + remediation steps

It is **not** an AI that has direct kubectl access or makes changes for you. It diagnoses. You decide what to do. This is the right design — you want AI to assist, not to kubectl delete things at 2 AM.

### Supported AI Backends

K8sGPT supports 15+ AI backends:
- OpenAI (GPT-4o, GPT-4)
- Anthropic Claude
- Google Gemini
- Amazon Bedrock
- Azure OpenAI
- **Local models via Ollama** (my recommendation for sensitive production clusters — data never leaves your infra)

---

## Installation and Setup

### Prerequisites

- `kubectl` configured with access to your cluster
- An AI backend (OpenAI API key, or local Ollama)

### Install K8sGPT CLI

```bash
# macOS
brew install k8sgpt

# Linux (binary)
curl -LO https://github.com/k8sgpt-ai/k8sgpt/releases/latest/download/k8sgpt_Linux_x86_64.tar.gz
tar xf k8sgpt_Linux_x86_64.tar.gz
sudo mv k8sgpt /usr/local/bin/

# Verify
k8sgpt version
```

### Configure AI Backend

```bash
# Option 1: OpenAI
k8sgpt auth add --backend openai --model gpt-4o
# Enter your OpenAI API key when prompted

# Option 2: Local Ollama (recommended for production — zero data egress)
# First install Ollama and pull a model
ollama pull llama3:8b
# Then configure K8sGPT
k8sgpt auth add --backend localai --model llama3:8b \
  --baseURL http://localhost:11434/v1

# List configured backends
k8sgpt auth list
```

---

## Using K8sGPT in CLI Mode (Incident Response)

### Basic Analysis

```bash
# Analyse entire cluster
k8sgpt analyse --explain

# Analyse specific namespace
k8sgpt analyse --explain --namespace production

# Analyse specific resource type only
k8sgpt analyse --explain --filter Pod

# Output as JSON for automation
k8sgpt analyse --explain --output json
```

### Sample Output (Real)

```
100% |████████████████████████████████████████|

AI Provider: openai

0: Pod production/payment-api-7d4b9c
Error: Back-off restarting failed container

Explanation:
The payment-api pod is experiencing CrashLoopBackOff. Analysis of the
previous container logs indicates the application is exiting with code 1
immediately after startup.

Root cause: The DATABASE_URL environment variable references a secret
'db-credentials' in namespace 'production', but this secret does not
exist. The application fails to connect to the database and exits.

Suggested remediation:
1. Verify the secret exists: kubectl get secret db-credentials -n production
2. If missing, create it: kubectl create secret generic db-credentials \
   --from-literal=url=postgres://... -n production
3. Check the pod's env spec references the correct secret name and key
```

This output took **22 seconds** to generate. Manual debugging: 15–30 minutes.

### Available Filters (Analysers)

```bash
# List all available analysers
k8sgpt filters list

# Common useful filters
k8sgpt analyse --explain --filter Pod          # Pod health issues
k8sgpt analyse --explain --filter Service      # Service + endpoint issues
k8sgpt analyse --explain --filter PersistentVolumeClaim  # Storage issues
k8sgpt analyse --explain --filter Ingress      # Ingress misconfigs
k8sgpt analyse --explain --filter Certificate  # cert-manager cert expiry
```

---

## Deploying the K8sGPT Operator (Continuous Monitoring)

The CLI is for on-demand use. The **operator** runs inside the cluster and continuously watches for issues, creating `Result` custom resources that you can alert on.

### Install via Helm

```bash
helm repo add k8sgpt https://charts.k8sgpt.ai/
helm repo update

helm install k8sgpt-operator k8sgpt/k8sgpt-operator \
  --namespace k8sgpt-operator-system \
  --create-namespace
```

### Create the K8sGPT Configuration

```yaml
# k8sgpt-config.yaml
apiVersion: core.k8sgpt.ai/v1alpha1
kind: K8sGPT
metadata:
  name: k8sgpt
  namespace: k8sgpt-operator-system
spec:
  ai:
    enabled: true
    model: gpt-4o
    backend: openai
    secret:
      name: k8sgpt-openai-secret
      key: openai-api-key
  noCache: false
  filters:
    - Pod
    - Service
    - PersistentVolumeClaim
    - Ingress
    - Certificate
  sink:
    type: slack
    webhook: https://hooks.slack.com/services/YOUR/WEBHOOK/URL
  anonymize: true   # removes actual values, sends only structure
```

```bash
# Create the OpenAI secret
kubectl create secret generic k8sgpt-openai-secret \
  --from-literal=openai-api-key=sk-... \
  -n k8sgpt-operator-system

# Apply the config
kubectl apply -f k8sgpt-config.yaml

# Watch Results CRDs being created
kubectl get results -n k8sgpt-operator-system -w
```

### What a Result CRD Looks Like

```yaml
apiVersion: core.k8sgpt.ai/v1alpha1
kind: Result
metadata:
  name: pod-payment-api-crashloop
  namespace: k8sgpt-operator-system
spec:
  kind: Pod
  name: production/payment-api-7d4b9c
  error:
    - text: "Back-off restarting failed container"
      sensitive: []
  details: |
    Root cause: Missing database secret 'db-credentials'.
    The application cannot connect to the database on startup.
    Action: kubectl create secret generic db-credentials ...
```

This CRD can trigger alerts, webhooks, or automated remediation workflows.

---

## Slack Integration: AI Alerts in Real-Time

With the sink configured, K8sGPT sends Slack messages like:

```
🚨 K8sGPT Alert — production cluster

Pod: production/payment-api-7d4b9c
Issue: CrashLoopBackOff

AI Analysis:
Missing secret 'db-credentials' in namespace 'production'.
Application fails to connect to database on startup.

Action Required:
kubectl create secret generic db-credentials \
  --from-literal=url="postgres://..." \
  -n production

Confidence: HIGH
```

Your on-call engineer gets AI-generated root cause analysis **before** they even open the terminal.

---

## 7 Days in Production: Real Results

I deployed K8sGPT Operator on our staging and production clusters for one week. Here's what it caught:

| Day | Issue Found | Time to Diagnose (Before) | Time with K8sGPT |
|-----|-------------|--------------------------|-------------------|
| 1 | Missing ConfigMap reference | 25 min | 1 min |
| 2 | ImagePullBackOff — ECR token expired | 10 min | 45 sec |
| 3 | PVC stuck in Pending — wrong storage class | 30 min | 2 min |
| 4 | Liveness probe path changed after refactor | 45 min | 3 min |
| 5 | Service selector mismatch (typo in label) | 20 min | 1 min |
| 6 | Certificate near expiry (cert-manager) | Caught proactively | N/A |
| 7 | OOMKilled — JVM heap > container limit | 40 min | 2 min |

**Total time saved: ~3.5 hours in one week.** On a team of 5 engineers, that's 17.5 hours/week, ~70 hours/month of toil eliminated.

---

## Production Tips and Gotchas

**Use `anonymize: true` in production.** The operator strips actual values (passwords, secrets) before sending to the AI. Only the structure is sent. Still, review what gets sent if you're in a highly regulated environment.

**Prefer local Ollama for sensitive clusters.** If your logs contain PII or financial data, run Llama 3 or Mistral locally via Ollama. Zero data leaves your network.

**Not all analyses are correct.** K8sGPT is an assistant, not an oracle. Validate its suggestions before applying — especially on stateful workloads.

**Combine with Robusta for auto-remediation.** Robusta can trigger playbooks when a Result CRD is created. K8sGPT diagnoses; Robusta acts. (Use automation carefully — test in staging first.)

---

## Installing Locally for the Batch 42 Bootcamp

If you're in CloudDevOpsHub Batch 42, here's how to get K8sGPT running with a local Kubernetes cluster in 10 minutes:

```bash
# 1. Start local cluster
kind create cluster --name devops-lab

# 2. Install K8sGPT
brew install k8sgpt  # or download binary

# 3. Install Ollama + pull Llama 3
curl -fsSL https://ollama.ai/install.sh | sh
ollama pull llama3:8b

# 4. Configure K8sGPT with local model
k8sgpt auth add --backend localai \
  --model llama3:8b \
  --baseURL http://localhost:11434/v1

# 5. Deploy a broken app to test
kubectl create deployment broken-app \
  --image=nginx:nonexistent-tag

# 6. Analyse and watch the magic
k8sgpt analyse --explain
```

---

## The Bottom Line

K8sGPT does not replace platform engineers. It gives them superpowers at 2 AM.

It's CNCF Sandbox — production-ready, vendor-neutral, and improving fast. The operator model means it fits naturally into Kubernetes-native workflows. The local model support means you have no excuse not to use it even in locked-down environments.

Start with the CLI for incident response. Graduate to the operator for continuous monitoring. Integrate with Slack for your on-call workflow.

Your MTTR just dropped by 60%. You're welcome.

---

**Want to try this in a structured environment?**  
[CloudDevOpsHub Batch 42](https://clouddevopshub.com) covers K8sGPT, AIOps tools, and real Kubernetes production scenarios over 55 days.

*Contributed by [@clouddevopshub](https://github.com/clouddevopshub) · [CloudDevOpsHub Community](https://community.clouddevopshub.com)*
