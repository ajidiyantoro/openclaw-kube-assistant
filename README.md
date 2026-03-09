# OpenClaw-Kube: AI Assistant for Kubernetes

This project provides a comprehensive guide on building an AI Assistant specifically designed to operate Kubernetes clusters using **OpenClaw**. 

OpenClaw runs directly within your Kubernetes cluster and leverages the **OpenClaw Operator** to simplify configuration management through Custom Resource Definitions (CRDs). This setup allows you to interact with your cluster using natural language via various channels like Telegram or a Web UI.

---

## Table of Contents
- [Prerequisites](#prerequisites)
- [Step 1: Install OpenClaw Operator](#step-1-install-openclaw-operator)
- [Step 2: Configure Secrets](#step-2-configure-secrets)
- [Step 3: Deploy OpenClaw Instance](#step-3-deploy-openclaw-instance)
- [Step 4: Deploy OpenClaw Self-Configuration](#step-4-deploy-openclaw-self-configuration)
- [Step 5: Access the OpenClaw UI](#step-5-access-the-openclaw-ui)
- [Step 6: Configure RBAC (Permissions)](#step-6-configure-rbac-permissions)
- [References](#references)

---

## Prerequisites

Before you begin, ensure you have the following:
- **Kubernetes Cluster**: Version 1.24 or higher.
- **Helm**: Version 3 or higher (used for installing the operator).
- **kubectl**: Installed and configured to access your cluster.
- **AI API Key**: An API key from OpenAI (GPT) or Google (Gemini).
- **Telegram Bot Token**: (Optional) If you want to interact via Telegram.

---

## Step 1: Install OpenClaw Operator

The **OpenClaw Operator** is the "brain" that manages OpenClaw resources in your cluster. It listens for changes to OpenClaw CRDs and ensures the actual state matches your configuration.

Install the operator using Helm into the `openclaw-system` namespace:

```bash
helm install openclaw-operator oci://ghcr.io/openclaw-rocks/charts/openclaw-operator \
  --namespace openclaw-system \
  --create-namespace
```

---

## Step 2: Configure Secrets

OpenClaw requires credentials to connect to AI models and chat platforms. These sensitive details are stored securely as Kubernetes Secrets.

Refer to the `secrets.yaml` file provided in this project:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: openclaw-secrets
  namespace: openclaw-system
type: Opaque
stringData:
  OPENAI_API_KEY: "your-openai-api-key"
  TELEGRAM_BOT_TOKEN: "your-telegram-bot-token"
  # Add other keys if needed (e.g., GEMINI_API_KEY)
```

**Important:** Replace the placeholder values with your actual API keys. Ensure the namespace matches your installation (default: `openclaw-system`). Apply the file:

```bash
kubectl apply -f secrets.yaml
```

---

## Step 3: Deploy OpenClaw Instance

The `OpenClawInstance` resource defines the core deployment of your AI agent. It configures the infrastructure, persistence (storage), and integration channels like Telegram.

```bash
kubectl apply -f openclawinstance.yaml
```

This will trigger the operator to create the necessary Pods, Services, and Storage Volumes for the OpenClaw agent.

---

## Step 4: Deploy OpenClaw Self-Configuration

The `OpenClawSelfConfig` resource contains the "personality" and "skills" of your agent. This includes:
- **System Prompts**: Instructions on how the AI should behave.
- **Knowledge Base**: Specific information or documentation the AI can reference.
- **Tools**: Capabilities the AI can use, such as running `kubectl` commands.

```bash
kubectl apply -f openclawselfconfig.yaml
```

---

## Step 5: Access the OpenClaw UI

Once everything is running, you can access the OpenClaw dashboard via your web browser.

1. **Retrieve the Access Token:**
   The UI is protected by a token stored in a secret. Run this command to get the decoded token:
   ```bash
   kubectl get secret -n openclaw-system openclaw-gateway-token -o jsonpath='{.data.token}' | base64 -d
   ```
   Copy the output value.

2. **Start Port Forwarding:**
   Since the UI service is internal to the cluster, use `port-forward` to access it locally:
   ```bash
   kubectl port-forward -n openclaw-system svc/openclaw-gateway 18789:18789
   ```

3. **Open in Browser:**
   Navigate to the following URL:
   `http://localhost:18789/?token=<YOUR_TOKEN>`
   *(Replace `<YOUR_TOKEN>` with the value you retrieved in step 1)*

---

## Step 6: Configure RBAC (Permissions)

**RBAC (Role-Based Access Control)** is crucial. It defines what the AI agent is allowed to do within your cluster. Without RBAC, the AI won't be able to list Pods, check logs, or troubleshoot issues.

Apply the provided RBAC configuration:
```bash
kubectl apply -f rbac.yaml
```

> [!CAUTION]
> **Security Warning:** Be extremely careful when granting RBAC permissions. If you give the AI `delete` permissions, it can potentially delete critical resources. We strongly recommend starting with **Read-Only** access in specific namespaces to ensure safety.

---

## References

For further information and advanced configurations, please refer to:
- **OpenClaw Operator Documentation:** [https://github.com/openclaw-rocks/k8s-operator](https://github.com/openclaw-rocks/k8s-operator)
- **Official OpenClaw Documentation:** [https://docs.openclaw.ai](https://docs.openclaw.ai)
