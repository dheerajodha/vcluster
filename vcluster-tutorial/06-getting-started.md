# Getting Started with vCluster

Now that you understand what vCluster is and why it's useful, let's walk through how to actually use it.

## Prerequisites: What You Need

Think of this like preparing for a road trip:

### Required (Must Have):
1. **A Kubernetes cluster** - This is your host cluster (the "building" in our analogies)
   - Can be: Docker Desktop, Minikube, Kind, or any cloud Kubernetes (GKE, EKS, AKS)
   - Minimum version: Kubernetes 1.26+

2. **kubectl** - The command-line tool to talk to Kubernetes
   - Like having a phone to call the building manager

3. **vCluster CLI** - The tool to create and manage virtual clusters
   - Like having an app to manage your apartment

### Optional (Nice to Have):
- **Helm** - A package manager for Kubernetes (version 3.10.0+)
- Basic understanding of Kubernetes concepts

---

## Step 1: Install the vCluster CLI

The vCluster CLI is a simple command-line tool. Pick your operating system:

### On macOS (using Homebrew):
```bash
brew install loft-sh/tap/vcluster
```

### On Linux:
```bash
curl -L -o vcluster "https://github.com/loft-sh/vcluster/releases/latest/download/vcluster-linux-amd64"
chmod +x vcluster
sudo mv vcluster /usr/local/bin
```

### On Windows (using PowerShell):
```powershell
md -Force "$Env:APPDATA\vcluster"
Invoke-WebRequest -URI "https://github.com/loft-sh/vcluster/releases/latest/download/vcluster-windows-amd64.exe" -o $Env:APPDATA\vcluster\vcluster.exe
$env:Path += ";" + $Env:APPDATA + "\vcluster"
```

### Verify Installation:
```bash
vcluster --version
```

You should see something like: `vcluster version 0.30.0`

---

## Step 2: Make Sure You Have a Kubernetes Cluster

### If You Don't Have One Yet:

**Option 1: Try vCluster in Your Browser (Easiest!)**
No installation needed! Visit: https://killercoda.com/vcluster

**Option 2: Docker Desktop (Recommended for Beginners)**
1. Install Docker Desktop
2. Enable Kubernetes in Docker Desktop settings
3. Done! You have a local cluster

**Option 3: Minikube**
```bash
# Install minikube
brew install minikube  # macOS
# or download from: https://minikube.sigs.k8s.io/docs/start/

# Start a cluster
minikube start
```

### Verify Your Kubernetes Cluster:
```bash
kubectl get nodes
```

You should see at least one node listed.

---

## Step 3: Create Your First Virtual Cluster

This is the exciting part! Creating a virtual cluster is incredibly simple.

### The Command:
```bash
vcluster create my-first-vcluster --namespace team-demo
```

Let's break this down:
- `vcluster create` - The command to create a new virtual cluster
- `my-first-vcluster` - The name of your virtual cluster (choose any name)
- `--namespace team-demo` - Creates it in a namespace called "team-demo"

### What Happens:
```
Creating namespace team-demo
Creating virtual cluster my-first-vcluster in namespace team-demo

  ✓ Virtual cluster created successfully!
  ✓ Switched kubectl context to vcluster_my-first-vcluster_team-demo

You can now use kubectl to interact with your virtual cluster!
```

**That's it!** In about 30 seconds, you have a fully functional Kubernetes cluster.

---

## Step 4: Use Your Virtual Cluster

Now you're automatically connected to your virtual cluster. Everything you do with `kubectl` affects only this virtual cluster.

### Try Some Commands:

**See namespaces in your virtual cluster:**
```bash
kubectl get namespaces
```

You'll see the default Kubernetes namespaces (default, kube-system, etc.). This is YOUR virtual cluster!

**Create a test deployment:**
```bash
kubectl create deployment nginx --image=nginx
```

**Check it's running:**
```bash
kubectl get pods
```

**Create a service:**
```bash
kubectl expose deployment nginx --port=80 --type=ClusterIP
```

**See your services:**
```bash
kubectl get services
```

### The Magic:
All of this is running in your virtual cluster, completely isolated from:
- Other virtual clusters
- The host cluster (to you, the host cluster is invisible)
- Other users

---

## Step 5: Understanding Context Switching

When you create a vCluster, your `kubectl` automatically switches to it. But you can switch back and forth.

### List All vClusters:
```bash
vcluster list
```

Output:
```
NAME                  NAMESPACE    STATUS    CONNECTED
my-first-vcluster    team-demo    Running   Yes
```

### Connect to a vCluster:
```bash
vcluster connect my-first-vcluster --namespace team-demo
```

### Disconnect (Return to Host):
```bash
vcluster disconnect
```

### The Analogy:
Think of it like switching between different phone lines:
- `vcluster connect` = Pick up the phone for your apartment (virtual cluster)
- `vcluster disconnect` = Put down that phone, pick up the building manager's phone (host cluster)

---

## Step 6: Explore What's Possible

Now that you have a virtual cluster, you can do ANYTHING you'd do with a regular Kubernetes cluster:

### Install Applications:
```bash
# Install a simple web app
kubectl create deployment hello --image=gcr.io/google-samples/hello-app:1.0
kubectl expose deployment hello --port=8080
```

### Use Helm Charts:
```bash
# Add a chart repository
helm repo add bitnami https://charts.bitnami.com/bitnami

# Install something (like WordPress)
helm install my-wordpress bitnami/wordpress
```

### Create Namespaces:
```bash
kubectl create namespace dev
kubectl create namespace staging
kubectl create namespace production
```

**Remember:** All of this is isolated in YOUR virtual cluster!

---

## Step 7: Cleanup (When You're Done)

Virtual clusters are easy to clean up.

### Delete Your Virtual Cluster:
```bash
vcluster delete my-first-vcluster --namespace team-demo
```

**What Happens:**
- Your virtual cluster is deleted
- All resources inside it are deleted
- The namespace is cleaned up
- Your kubectl returns to the host cluster

**Important:** This deletes EVERYTHING in the virtual cluster. Make sure you've saved anything important!

---

## Try the Browser Playground (No Installation!)

Want to experiment without installing anything? Try vCluster in your browser:

**Visit:** https://killercoda.com/vcluster

You'll get:
- A ready-to-use Kubernetes cluster
- vCluster pre-installed
- An interactive terminal
- Step-by-step tutorials

Perfect for:
- Learning without commitment
- Testing before installing
- Sharing with teammates
- Quick demos

---

## Common Operations Cheat Sheet

Here's a quick reference for common vCluster operations:

```bash
# Create a virtual cluster
vcluster create <name> --namespace <namespace>

# List all virtual clusters
vcluster list

# Connect to a virtual cluster
vcluster connect <name> --namespace <namespace>

# Disconnect from virtual cluster
vcluster disconnect

# Delete a virtual cluster
vcluster delete <name> --namespace <namespace>

# Pause a virtual cluster (sleep mode)
vcluster pause <name> --namespace <namespace>

# Resume a paused virtual cluster
vcluster resume <name> --namespace <namespace>

# Get vCluster status
vcluster list
```

---

## Advanced: Creating Multiple Virtual Clusters

One of vCluster's superpowers is creating many virtual clusters easily.

### Example: Create Environments for Different Teams

```bash
# Team A's cluster
vcluster create team-a --namespace team-a

# Team B's cluster
vcluster create team-b --namespace team-b

# Team C's cluster
vcluster create team-c --namespace team-c
```

Now you have three completely isolated Kubernetes environments!

### Switch Between Them:
```bash
# Work on Team A's cluster
vcluster connect team-a --namespace team-a
kubectl get pods  # See Team A's pods

# Switch to Team B
vcluster connect team-b --namespace team-b
kubectl get pods  # See Team B's pods (different from Team A)
```

---

## Real-World Workflow Example

Let's see a realistic development workflow:

### Scenario: You Need to Test a New Feature

```bash
# 1. Create a test environment
vcluster create feature-auth-v2 --namespace testing

# 2. Your kubectl is now connected to this new cluster
# 3. Deploy your application
kubectl apply -f my-app.yaml

# 4. Run your tests
kubectl apply -f test-job.yaml
kubectl logs -f job/my-test-job

# 5. Feature works! Now deploy to dev environment
vcluster connect dev-environment --namespace dev-team

# 6. Deploy to dev
kubectl apply -f my-app.yaml

# 7. Clean up your test environment
vcluster delete feature-auth-v2 --namespace testing
```

**Total time:** A few minutes!
**Without vCluster:** Could take days to get a test cluster provisioned!

---

## Configuration: Customizing Your Virtual Cluster

You can customize virtual clusters using a configuration file.

### Create a `vcluster.yaml`:
```yaml
# Enable sleep mode (pause when inactive)
controlPlane:
  sleepMode:
    enabled: true
    sleepAfter: 3600  # Sleep after 1 hour of inactivity

# Set resource limits
controlPlane:
  statefulSet:
    resources:
      requests:
        cpu: 100m
        memory: 256Mi
      limits:
        cpu: 500m
        memory: 512Mi
```

### Create with Configuration:
```bash
vcluster create my-vcluster -f vcluster.yaml --namespace my-namespace
```

---

## Next Steps

Now that you've created your first virtual cluster, explore more:

### Learn More:
1. **Official Documentation:** https://www.vcluster.com/docs
2. **Architecture Deep Dive:** Review the architecture diagrams
3. **Advanced Configurations:** Explore different deployment modes
4. **Community:** Join the Slack community at https://slack.loft.sh

### Try These Next:
- Create multiple virtual clusters for different purposes
- Experiment with sleep mode to see cost savings
- Try deploying real applications
- Explore the different architecture modes (shared, dedicated, private nodes)

### Real Projects to Try:
1. **Set up dev/staging/production environments** using three virtual clusters
2. **Create a test environment** that auto-deletes after tests complete
3. **Build a self-service platform** where developers can create their own clusters
4. **Experiment with GPU workloads** if you have GPU access

---

## Getting Help

### Documentation:
- Main docs: https://www.vcluster.com/docs
- Quick start: https://www.vcluster.com/docs/get-started

### Community:
- Slack: https://slack.loft.sh (5,000+ members)
- GitHub: https://github.com/loft-sh/vcluster
- LinkedIn: Follow updates and case studies

### Support:
- GitHub Issues: Report bugs or request features
- Community Slack: Ask questions and share experiences

---

## Congratulations!

You now understand:
- What vCluster is and why it exists
- How it works under the hood
- Different deployment architectures
- Real-world use cases
- How to create and use virtual clusters

**Remember:** vCluster is all about giving you the isolation of separate clusters with the efficiency of shared infrastructure. It's like having your own apartment in a well-managed building!

Happy clustering! 🚀
