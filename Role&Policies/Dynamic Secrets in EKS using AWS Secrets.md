Dynamic Secrets in EKS using AWS Secrets Manager + CSI Driver

Managing secrets in Kubernetes often turns into a game of “who updated what, where, and when.” Hardcoding .env files? Fragile. Kubernetes Secrets? Better, but still static unless rotated manually.

Let’s build something smarter.

In this guide, we will:

Store secrets in AWS Secrets Manager
Mount them into pods in Amazon EKS
Automatically convert them into a .env file
Ensure updates reflect inside running pods without redeploying 🚀
🧠 Architecture Overview

Think of this as a living pipeline where secrets flow like electricity:

AWS Secrets Manager
        ↓
CSI Driver (sync + mount)
        ↓
Pod filesystem (/mnt/secrets)
        ↓
.env file generator (sidecar)
        ↓
Application reads it
⚙️ Step 1: Install Secrets Store CSI Driver

We install the Kubernetes CSI driver and AWS provider.

helm repo add secrets-store-csi-driver https://kubernetes-sigs.github.io/secrets-store-csi-driver/charts

helm install csi-secrets secrets-store-csi-driver/secrets-store-csi-driver \
  --namespace kube-system

kubectl apply -f https://raw.githubusercontent.com/aws/secrets-store-csi-driver-provider-aws/main/deployment/aws-provider-installer.yaml

Enable rotation (important for auto updates):

helm upgrade csi-secrets secrets-store-csi-driver/secrets-store-csi-driver \
  --namespace kube-system \
  --set rotationPollInterval=30s
🔐 Step 2: IAM Role for Secrets Access

Create a minimal IAM policy:
Key Points:
Use Web Identity (OIDC)
Attach to a role (e.g., eks-secrets-role)
This role will be assumed by your Kubernetes ServiceAccount

🧾 Step 3: Kubernetes RBAC Setup

🧩 Step 4: Service Account with IAM Role

This is the bridge between Kubernetes and AWS IAM.

📦 Step 5: SecretProviderClass

Create a SecretProviderClass.

This tells the CSI driver what to fetch and how to map it.

🚀 Step 6: Pod with Auto .env Generation

Here’s where things get interesting.

We use a sidecar container to continuously regenerate .env from mounted secrets.

🔄 How Auto-Update Works

This setup behaves like a heartbeat:

Secrets updated in AWS Secrets Manager
CSI Driver refreshes mounted files (every 30s)
Sidecar detects changes and rewrites .env
App reads updated values instantly

No pod restart. No redeploy. No drama.

🧪 Validation

Exec into the pod:

kubectl exec -it app-auto-env -- sh

Check:

cat /app/.env

Update a secret in AWS… wait ~30 seconds… check again.

You’ll see the new value magically appear 🪄

⚠️ Best Practices
Avoid Resource: "*" in production → scope secrets
Use namespaces for isolation
Add liveness checks if your app depends on .env
Consider reloading app config dynamically (e.g., SIGHUP)
🎯 Conclusion

You’ve built a self-healing secret pipeline:

Centralized secrets
No hardcoding
Automatic rotation
Zero downtime updates

It’s like giving your pods a quiet whisper of truth every few seconds instead of shouting secrets during deployment.