---
title: "CYBER LAB 14 - Kubernetes Deployment and Security"
parent: Labs
nav_order: 14
---

# CYBER LAB 14 - Kubernetes Deployment and Security
{: .no_toc }

<details open markdown="block">
  <summary>Contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

---

## Overview

In this lab, you will build a three-machine Kubernetes cluster with `kubeadm`. One Rocky Linux 9 machine will host the control plane; two will be worker nodes. All three machines will use **containerd** as the container runtime and **Calico** for pod networking and network policy. You will deploy a sample application, test it, and apply basic workload security controls.

This is a learning environment, not a production deployment. The control plane is a single point of failure, SELinux is already permissive, and the cluster administrator kubeconfig is highly privileged. The lab asks you to secure the parts you can while recording these limitations.

Much of this lab is based on [this devopscube blog post](https://devopscube.com/setup-kubernetes-cluster-kubeadm/), so feel free to reference it for more information and potential troubleshooting help.

### Learning objectives

By the end of the lab, you should be able to:

- Explain the roles of `kubeadm`, `kubelet`, `kubectl`, containerd, and a CNI plugin.
- Prepare Rocky Linux hosts for Kubernetes and configure the required kernel networking behavior.
- Verify instructor-provided network and firewall prerequisites for cluster traffic.
- Initialize a control plane, join workers, and verify cluster health.
- Deploy, scale, inspect, and remove a Kubernetes application.
- Apply namespace-level pod security and network policy controls.
- Document security tradeoffs and identify reasonable next steps for hardening.

### Topology and values

You can use your normal account to log into the machines at the following ip addresses:

| Role | Hostname | Private IP |
|---|---|---|
| Control plane | `lab14-control` | `172.19.x.5` |
| Worker 1 | `lab14-worker1` | `172.19.x.6` |
| Worker 2 | `lab14-worker2` | `172.19.x.7` |

Also record:

- **Pod network CIDR:** `192.168.0.0/16` for this lab (CIDR is important to work with calico defaults)
- **Kubernetes minor version:** `v1.36`
- **Calico version:** `v3.33.1`

Commands labeled **ALL MACHINES** must be run on the control plane and both workers. Commands labeled **CONTROL PLANE** or **WORKER** are role-specific.

---

## 1. Inspect the provisioned machines

Connect to each machine and confirm the expected baseline:

```bash
hostnamectl
free -h
swapon --show
getenforce
```

Verify all three hosts can resolve one another by hostname and can reach one another over the private network. If hostnames do not resolve, ask whether the lab environment provides DNS or add the instructor-provided host/IP mappings to `/etc/hosts` on **all machines**. Do not guess addresses.

Expected starting conditions include swap off and SELinux permissive. You won't need to touch host firewall settings in this lab, since kubernetes network traffic is a little complicated for the scope of this lab.

---

## 2. Configure hostnames, time, and kernel networking

### 2.1 Set and verify hostnames

Each machine is configured with a hostname by which it should be reachable. Ensure all three machines have consistent name resolution. In `/etc/hosts`, add the same three entries on every machine, replacing the example values (the entry should also include the machines own external address):

```text
<CONTROL_PLANE_IP>  <control-plane-hostname>
<WORKER_1_IP>       <worker-1-hostname>
<WORKER_2_IP>       <worker-2-hostname>
```

Verify from each machine:

```bash
getent hosts <control-plane-hostname> <worker-1-hostname> <worker-2-hostname>
timedatectl
```

### 2.2 Load required kernel modules and sysctl settings

On **ALL MACHINES**, you need to load some kernel modules and change some sysctl settings. First, for the kernel modules, populate `/etc/modules-load.d/k8s.conf` with the following content:
```
overlay
br_netfilter
```

That will mark those modules to be loaded on boot, and you need to run `modprobe <module>` for each to actually enable them now. `overlay` enables OverlayFS, which is a filesystem that containerd can use to combine layers in an image to make stuff writeable. `br_netfilter` allows traffic to hit kernel netfilter hooks, something necessary for container networking with this configuration.

Next, in `/etc/sysctl.d/99-kubernetes-cri.conf`, populate the following `sysctl` rules, which let netfilter actually do its thing and enable forwarding:
```
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
```

After that file is populated, you can run `sysctl --system` to actually apply those configurations. You can check / verify these values with `lsmod` and `sysctl` if you want.

---

## 3. Notes about network

You won't need to configure any networking stuff on the host for this lab. Later on, you will use Calico to handle firewall rules to your kubernetes node, but we're excluding a manually configured firewall for this lab. The following ports, however, are the ones that you would likely need to enable:

| Node | Protocol | Direction | Port Range | Purpose | Used By |
|---|---|---|---|---|---|
| Control Plane | TCP | Inbound | 6443 | Kubernetes API Server | All |
| Control Plane | TCP | Inbound | 2379-2380 | etcd server client API | kube-apiserver, etcd |
| All Nodes | TCP | Inbound | 10250 | Kubelet API | Self, Control plane |
| Control Plane | TCP | Inbound | 10251/10259 | kube-scheduler | Self |
| Control Plane | TCP | Inbound | 10252/10257 | kube-controller-manager | Self |
| Worker Node(s) | TCP | Inbound | 30000-32767 | NodePort Services | All |
| All Nodes | UDP | Inbound | 4789 | Calico VXLAN overlay | All |
| All Nodes | TCP | Inbound | 5473 | Calico Typha connections | All|

And honestly, that list is incomplete. You might also need TCP 179 depending on calico configuration and there are probably one or two more that would be notable in certain setups. Thus, we're not having you touch it.

Networking in Kubernetes / containers is complicated. There will be a resource when we get to exposing your service that will be useful to help you understand some more about it, but it's an interesting topic for independent research.

---

## 4. Install and configure containerd

Perform these steps on **ALL MACHINES**. Do not install or enable CRI-O or Docker Engine. Kubernetes will connect to containerd through its CRI socket.

### 4.1 Install containerd

Add the upstream Docker CentOS/RHEL package repository, then install only `containerd.io` (the containerd package is separate from Docker Engine):

```bash
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo dnf install -y containerd.io
containerd --version
```

### 4.2 Configure containerd

We'll be using the default configuration for containerd once it's installed, so replace the existing config with `sudo containerd config default | sudo tee /etc/containerd/config.toml >/dev/null`

Edit `/etc/containerd/config.toml` to ensure the following conditions are met in the toml:

1. Ensure `cri` is **not** listed in `disabled_plugins`
2. Set `SystemdCgroup = true` in the `runc` runtime options section. 

Then restart and enable the `containerd` service:

Do not proceed until containerd is active. The expected CRI socket is `/run/containerd/containerd.sock`.

---

## 5. Install Kubernetes tools

Run on **ALL MACHINES**. This lab uses the Kubernetes v1.36 package repository. Keeping all nodes on the same minor version makes the exercise reproducible, so don't update anything or stray from the given version.

Create the repository file at `/etc/yum.repos.d/kubernetes.repo` with the following contents:

```
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.36/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.36/rpm/repodata/repomd.xml.key
exclude=kubelet kubeadm kubectl cri-tools kubernetes-cni
```

Once the repo has been installed, install `kubelet`, `kubeadm`, and `kubectl` on your machine and start and enable the `kubelet` service, which manages all the kubernetes goodies (hint: you will need to use `--disableexcludes=kubernetes` to make sure `dnf` can bypass the `exclude=` statement in the repo file).

Make sure `kubeadm` and `kubectl` are running at the version you expected, and ensure that both `kubelet` and `containerd` are active before continuing.


---

## 6. Initialize the control plane

Run only on the **CONTROL PLANE**. Your control plane acts as the control point for your cluster, so you'll initialize and configure everything here before doing anything on any node machine. In this step, you will initialize kubernetes itself, then next step will configure the basic networking to support your final setup.

```bash
sudo kubeadm init \
  --apiserver-advertise-address="<control plane ip>" \
  --pod-network-cidr=<pod network with cidr> \
  --cri-socket=unix:///run/containerd/containerd.sock
```

The command may take several minutes. Save the `kubeadm join ...` command from the success output in a private place. It contains a temporary bootstrap token with secrets. You can generate a new join command later with `sudo kubeadm token create --print-join-command`.

Follow the other instructions in the command output to finish configuring the node, it should have you populate the configuration file in your home directory so that you can run `kubectl` commands without root perms.

Once you have done that, check the nodes state with `kubectl`. This base command is used for all of the control functions you will need to manage your cluster.
```bash
kubectl get nodes
```

At this stage, the control-plane node will show `NotReady` because the pod network has not been installed yet. This will change as we install the pod in the next couple steps.

---

## 7. Install Calico

[Calico](https://docs.tigera.io/calico/latest/about/) by Tigera is a unified networking, network security, and observability utility for Kubernetes. It will let you set up, manage, and secure all of the networking of your cluster pretty easily. Install Calico v3.33.1 using the Tigera Operator. Run on the **CONTROL PLANE** from a shell where `kubectl` works. For Kubernetes v1.36 and later, Calico's v3.33 instructions require installing the `projectcalico.org/v3` CRDs (Custom Resource Definitions) first:

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/v3_projectcalico_org.yaml
```

`kubectl create` creates a resource from a file or url or something else. Check that the Calico CRDs have registered before continuing by running `kubectl get crd`. You should see a lot of CRDs belonging to `projectcalico.org`. Once you have confirmed that, install the Tigera Operator:

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/tigera-operator.yaml
```

The manifest creates the `tigera-operator` namespace, service account, RBAC permissions, and operator Deployment. The Deployment then starts an operator pod. Check that those resources exist and the pod is running using the below commands. Note that the resources are separated by namespaces in kubernetes, and for most commands `kubectl` will use your default namespace. The `-n` command specifies that you want `kubectl` to use a specific namespace, which is an important addition. If you're using just one namespace (like once everything is set up if your application lives in just one namespace), you can also change what the default namespace is.

```bash
kubectl get namespace tigera-operator
kubectl -n tigera-operator get serviceaccounts,rolebindings,deployments,pods
kubectl get clusterroles tigera-operator tigera-operator-secrets
kubectl get clusterrolebindings tigera-operator
```

For any `get` command, too, you can use `-o wide` to include additional details if you would like more information or are troubleshooting.

Wait for the operator deployment and its `operator.tigera.io` CRDs (installations, apiservers, goldmanes, and whiskers) to become available before applying the Calico configuration. The operator registers these APIs asynchronously; applying the next manifest immediately can produce `no matches for kind "Installation"` errors.

```bash
kubectl -n tigera-operator rollout status deployment/tigera-operator --timeout=180s
kubectl get crd <full crd name>
```

If the rollout times out or a CRD does not become established, inspect `kubectl -n tigera-operator get pods` and `kubectl -n tigera-operator logs deployment/tigera-operator --tail=100` before continuing.

After the CRDs are established, apply the Calico configuration:

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/custom-resources.yaml
```

The standard custom resource uses the CIDR network specified in the lab as your pod network. If you initialized the cluster with the right IP ranges, this should work correctly.

Wait for Calico to become available. `watch` is great here because you can watch everything update in real time. Several of the resources will fail deploying at first with a message about failing to call a webhook, but that's normal. Just a byproduct of waiting for other components to deploy. This will take several minutes to fully finish, then you can continue.

```bash
watch kubectl get tigerastatus
```

Quit watch when it finishes (`Ctrl-C`) then inspect the system pods to see what tigera and calico created on your control plane. Using `-o wide` here tells you which node the pod is running on, which shows you that everything spawns on the control plane.

```bash
kubectl get pods -n tigera-operator
kubectl get pods -n calico-system -o wide
kubectl get nodes -o wide
```

Before continuing, check NetworkManager's Calico interface configuration on each host:

```bash
sudo cat /etc/NetworkManager/conf.d/calico.conf
```

The lab image should already mark Calico-created interfaces as unmanaged. Confirm the configuration excludes `cali*`, `vxlan.calico`, and (if present) `tunl*`. Calico needs to manage its own interfaces; NetworkManager must not reconfigure them. If the file is absent or does not exclude these interfaces, ask your instructor before changing the preconfigured image.

**Network checkpoint:** confirm the CNI pods are healthy and the instructor-provided network permits Calico’s required traffic. Inspect `kubectl describe node`, Calico pod logs, and `sudo journalctl -u containerd -u kubelet --since '10 minutes ago'`. If Calico cannot reach Typha on TCP 5473 or nodes cannot exchange VXLAN traffic on UDP 4789, report the failure to your instructor.

---

## 8. Join the two worker nodes

Run the saved join command as root (or with `sudo`) on **WORKER 1** and **WORKER 2**. It will resemble:

```bash
sudo kubeadm join <control-plane-ip>:6443 \
  --token <temporary-token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --cri-socket=unix:///run/containerd/containerd.sock
```

Use the exact token and hash produced by your control plane; do not reuse the placeholder values. If the token expired, create a new command on the control plane:

```bash
sudo kubeadm token create --print-join-command
```

Wait for Calico to start on the new nodes. From the **CONTROL PLANE**:

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
```

All three nodes should eventually show `Ready`. CoreDNS and Calico pods should be healthy. If a node does not join, verify time synchronization, hostname resolution, the instructor-provided network path to TCP 6443, the containerd socket, and the join command. Do not continue the lab until the nodes have successfully joined the cluster.

---

## 9. Verify cluster health and basic access

From the **CONTROL PLANE**, take a look at several status commands to verify that everything is functional and view some of the functionality of kubernetes.

`kubectl cluster-info` will show you the ips and urls related to your cluster management. These are internal services used to set everything up internally, and the API is exposed externally in case you want to automate anything.

`kubectl get nodes -o wide` will show you all of your node information, OS version, IP, etc.

`kubectl get pods -A -o wide` will show you all pods in all namespaces. This is a neat output to see because you can get a good network map from this view. Notice that several of the ips are your node ips (such as `kube-proxy-*` on each node and a `calico-node-*` on each node to manage network connections). There are also a lot of IP addresses in the `192.168.0.0/16` range for internal webhooks, node drivers, and other `calico-system` and `kube-system` services that are internal-only.

The control plane is intentionally tainted to prevent ordinary application workloads from being scheduled there. The two workers should host the sample application. Do not remove the control-plane taint in this lab.

---

## 10. Deploy and test a sample application

This step is based on Kubernetes's tutorial for [Deploy an App](https://kubernetes.io/docs/tutorials/kubernetes-basics/deploy-app/deploy-intro/). We will be using their example deployment with some additional modifications. READ THROUGH THE INFORMATION ON THAT PAGE. It'll take like 3 minutes and is really useful for understanding how everything relates to each other.

We talked about namespaces earlier, which are really useful for separating resources from each other and collectively managing shared resources. Create a namespace for this application called `lab-app`. Once that is created, you can apply [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) that Kubernetes provides to the namespace so that the cluster can have increased default security settings. For this lab, use the baseline profile for enforce and restricted for audit and warn. This will make it so that it gives a warning and logs any security concerns, but will be a little more permissive with what it runs. 

The container we use will throw a warning when it is deployed (since warn is set to restricted), but it will still deploy (because enforce is set to baseline). Deploy the sample application used by the Kubernetes Basics tutorial following the command in the tutorial BUT make sure you use `--namespace` to specify which namespace the application should be deployed into.

Once you have deployed the image, check it using something like the following commands:
```bash
kubectl -n lab-app rollout status deployment/kubernetes-bootcamp
kubectl -n lab-app get deployment,pods -o wide
```

Kubernetes lets you manage maximum resource pull and reservation of resources AND you can specify that replicas should be made. The following commands will add resource requirements and add replicas for the image. Once they have been completed, make sure the rollout finishes and then check the pods. Use `-o wide` to check pods so that you can see that the new replica exists on a different node than the original!

```bash
kubectl -n lab-app set resources deployment/kubernetes-bootcamp \
  --requests=cpu=100m,memory=64Mi \
  --limits=cpu=500m,memory=256Mi
kubectl -n lab-app scale deployment/kubernetes-bootcamp --replicas=2
```

Expose the application inside the cluster as a ClusterIP service. Services are Kubernetes way of exposing applications to the internet. Kubernetes also has a [Using a Service to Expose Your App](https://kubernetes.io/docs/tutorials/kubernetes-basics/expose/expose-intro/) tutorial THAT YOU SHOULD DEFINITELY READ. This gets a little confusing, and later you will need to know the different types of services. We'll use the default for now (pop quiz: what's the default?).

```bash
kubectl -n lab-app expose deployment/kubernetes-bootcamp --port=8080 --target-port=8080
kubectl -n lab-app get service
```

Check that both pods are running on worker nodes.

---

## 11. Apply and test a Calico network policy

Create a default-deny policy for ingress and egress. Add a narrow ingress rule that allows the labeled test client to reach the application on TCP 8080. Because egress is denied by default, also allow the test probes to use DNS and connect to the application. This lets the blocked-client test demonstrate ingress filtering instead of failing because its own egress was denied.

You can apply a network configuration (like a firewall but named) using a file. Write the following into a named yaml file for you to use.

~~~yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: lab-app
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-test-client-to-app
  namespace: lab-app
spec:
  podSelector:
    matchLabels:
      app: kubernetes-bootcamp
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              role: test-client
      ports:
        - protocol: TCP
          port: 8080
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-network-probe-egress
  namespace: lab-app
spec:
  podSelector:
    matchLabels:
      network-probe: "true"
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: kubernetes-bootcamp
      ports:
        - protocol: TCP
          port: 8080
    - ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
~~~

You can apply it with `kubectl apply` and then you should check the `networkpolicy` of the namespace to verify that the settings applied.
```bash
kubectl apply -f <policy file name>.yaml
kubectl -n lab-app get networkpolicy
```

The current service network type doesn't allow access to the whole internet, so we have only set up one pod label to be able to access our cluster and the web server running there. In Kubernetes, start a temporary client pod with the labels selected by the policies:

~~~bash
kubectl -n lab-app run test-client \
  --image=curlimages/curl:8.12.1 \
  --restart=Never \
  --labels=role=test-client,network-probe=true \
  --command -- sleep 3600
kubectl -n lab-app wait --for=condition=Ready pod/test-client --timeout=120s
~~~

Test the service from that client:

~~~bash
kubectl -n lab-app exec pod/test-client -- \
  curl --fail --max-time 5 http://kubernetes-bootcamp:8080/
~~~

The application should return a response., which means your setup is working!

To verify the ingress-policy, create a second probe without the `role=test-client` label. It has egress permission to attempt the connection, but the application's ingress policy should block it:

~~~bash
kubectl -n lab-app run blocked-client \
  --image=curlimages/curl:8.12.1 \
  --restart=Never \
  --labels=role=blocked-client,network-probe=true \
  --command -- sleep 3600
kubectl -n lab-app wait --for=condition=Ready pod/blocked-client --timeout=120s
kubectl -n lab-app exec pod/blocked-client -- \
  curl --fail --max-time 5 http://kubernetes-bootcamp:8080/ || echo 'Connection was blocked as expected.'
~~~

### Expose the application outside the cluster

Now we'll add a new rule to allow access to your cluster from the whole internet. Just like last time, make a yaml file with the following and apply it to your cluster. Note the structure of the file and what it allows and does not.

~~~yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-public-ingress
  namespace: lab-app
spec:
  podSelector:
    matchLabels:
      app: kubernetes-bootcamp
  policyTypes:
    - Ingress
  ingress:
    - from:
        - ipBlock:
            cidr: 0.0.0.0/0
      ports:
        - protocol: TCP
          port: 8080
~~~

Try curling your web server now. Can you?

(You can't lol). Your service needs a different *type* to allow that access. Here's where you have to do the slightest amount of thinking and PLEASE don't just throw this to AI. There are only 4 options, use the link above, and use that critical thinking that is a requirement for being a competent member of the workforce. What type of service allows for the service to be exposed on a specific port? Plug it into the below command to change its type to something allowing external access.

~~~bash
kubectl -n lab-app patch service kubernetes-bootcamp -p '{"spec":{"type":"<type>"}}'
~~~

You can verify that it's working and find what port it is being forwarded to by viewing the service. Once you have the port, try to curl it again! You should be able to access it remotely now, AND it'll be accessible from every IP address in your cluster, which is an added bonus.


---

## 12. Inspect workload security and cluster state

Review what Kubernetes is enforcing and what it is only warning about:

```bash
kubectl get namespace lab-app --show-labels
kubectl -n lab-app describe deployment kubernetes-bootcamp
kubectl -n lab-app describe pod -l app=kubernetes-bootcamp
kubectl -n lab-app get events --sort-by=.lastTimestamp
```

The namespace enforces the `baseline` Pod Security Standard. The `restricted` labels are set to `audit` and `warn`, so Kubernetes reports restricted-policy issues but does not block this sample. Record any warnings. In a follow-up, you can replace the sample image with a non-root application and attempt to enforce the `restricted` profile.

Review the host security posture on all machines:

```bash
getenforce
sudo systemctl is-enabled containerd kubelet
```

SELinux remains permissive in this lab image. Permissive mode logs policy denials but does not enforce them; do not claim that SELinux is providing mandatory access control here. Re-enabling enforcing mode requires a tested policy and is outside the scope of this lab.

---

## 13. Troubleshooting reference

### A node is `NotReady`

```bash
kubectl describe node <node-name>
kubectl get pods -A -o wide
sudo systemctl status kubelet containerd
sudo journalctl -u kubelet -u containerd --since '15 minutes ago'
```

Check that Calico is running on the affected host, the host address is correct, the containerd CRI socket is available, required sysctls are enabled, and the instructor-provided network allows the Calico traffic required by the configured dataplane (including UDP 4789 for VXLAN and TCP 5473 for Typha).

### Pods remain `Pending` or `ContainerCreating`

```bash
kubectl -n <namespace> describe pod <pod-name>
kubectl get events -A --sort-by=.lastTimestamp
sudo crictl pods
sudo crictl ps -a
```

Look for image pull failures, policy denials, CNI setup errors, or resource constraints. A `FailedCreatePodSandBox` event often points to CNI or runtime configuration.

### A node cannot join

Check name resolution, clock synchronization, the control-plane IP and instructor-provided network access to TCP 6443, and that the join token has not expired. Generate a new join command on the control plane rather than reusing an old token.

### A network policy test times out

Confirm Calico is available, both pods are Ready, the client labels are correct, the deployment listens on port 8080, and the policies select the intended pods. Inspect Calico pod logs and report any required network-path issue to your instructor.

---

## 14. Grading rubric (100 points)

The grader checks the live cluster and the three lab machines. Keep the cluster and its Kubernetes resources in place for grading.

| Section | What is checked | Points |
|---|---|---:|
| Cluster foundation | The three expected nodes are Ready at their assigned addresses and use Kubernetes v1.36 | 5 |
| Cluster foundation | `containerd` and `kubelet` are active and enabled on every node | 5 |
| Cluster foundation | `containerd` has CRI enabled and uses systemd cgroups | 5 |
| Cluster foundation | Required kernel modules and sysctl settings are loaded, configured persistently, and active | 5 |
| Cluster foundation | `kubelet`, `kubeadm`, and `kubectl` use v1.36 on every node | 5 |
| **Cluster foundation subtotal** |  | **25** |
| Cluster networking | Calico node, Typha, and operator pods are healthy | 10 |
| Cluster networking | Calico uses `192.168.0.0/16` and its operator and Project Calico APIs are registered | 5 |
| Cluster networking | NetworkManager excludes Calico-managed interfaces on every host | 5 |
| Cluster networking | CoreDNS, `kube-proxy`, and control-plane pods are present and Ready | 5 |
| **Cluster networking subtotal** |  | **25** |
| Workload and security | `lab-app` has baseline enforcement and restricted audit/warn Pod Security labels | 5 |
| Workload and security | The sample deployment has two Ready replicas on separate workers and the specified resource requests and limits | 10 |
| Workload and security | The application service is NodePort on port 8080 | 5 |
| Workload and security | Default deny covers ingress and egress in `lab-app` | 5 |
| Workload and security | The test-client ingress rule permits TCP 8080 to the application | 5 |
| Workload and security | Network probes have the required application and DNS egress rules | 5 |
| Workload and security | The public-ingress policy permits the application on port 8080 | 5 |
| Workload and security | `test-client` and `blocked-client` exist with the required labels and are Ready or have completed their sleep command | 10 |
| **Workload and security subtotal** |  | **50** |
| **Total** |  | **100** |

The temporary client pods run `sleep 3600`. The grader checks that both pods exist with the required labels and accepts them while Ready or after their sleep command completes, so grading still works if the one-hour sleep has ended and the pods remain in the namespace. It checks the policy definitions rather than re-running the curl probes.

## References

- [Kubernetes: Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [Kubernetes: Creating a cluster with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
- [Kubernetes: Container runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Kubernetes: Using kubectl to create a Deployment](https://kubernetes.io/docs/tutorials/kubernetes-basics/deploy-app/deploy-intro/)
- [Kubernetes: Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Kubernetes: Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Calico: Installing on on-premises deployments](https://docs.tigera.io/calico/latest/getting-started/kubernetes/self-managed-onprem/onpremises)
- [Calico: Quickstart guide](https://docs.tigera.io/calico/latest/getting-started/kubernetes/quickstart)
- [Calico: System requirements for Kubernetes](https://docs.tigera.io/calico/latest/getting-started/kubernetes/requirements)
- [DevOpsCube: Setup Kubernetes Cluster using kubeadm](https://devopscube.com/setup-kubernetes-cluster-kubeadm/)