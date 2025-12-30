# Setting-up kubeadm based Kubernetes Cluster using Vagrant

## Prerequisites

- Oracle VirtualBox (https://www.virtualbox.org/wiki/Downloads)
- Vagrant (https://developer.hashicorp.com/vagrant/install)
- Visual Studio Code (https://code.visualstudio.com/download)
- Git (https://git-scm.com/install/)

## Kubernetes Cluster Setup Details

- **Control plane node** x1
  - 2 CPU, 2 GB memory
  - OS: Ubuntu 24.04 LTS (bento/ubuntu-24.04)
- **Worker nodes** x2

  - 1 CPU, 2 GB memory
  - OS: Ubuntu 24.04 LTS (bento/ubuntu-24.04)

- 10.X.X.X/X network range with static IPs for both master and worker nodes.
- Pod CIDR Range: 192.168.0.0/16

## Kubernetes Cluster - Components and Versions

- Kubernetes: v1.34
- Container Runtime: containerd v2.2.0
- runc: v1.3.3
- CNI Plugins: v1.6.0 (optional, commented out - Calico provides its own)
- crictl: v1.34.0
- Network Plugin: Calico

## Kubeadm based K8s Cluster Port specifications

Kindly make sure all the ports are allowed for the master and the worker nodes.

### Inbound control plane node ports

```
Port range  Purpose                   Used by
==========  ========================  ========
6643        Kubernetes API server     All
2379–2380   etcd server client API    kube-apiserver, etcd
10250       Kubelet API               self, control plane
10259       kube-scheduler            self
10257       kube-controller-manager   self
```

### Inbound worker node ports

```
Port range  Purpose                   Used by
==========  ========================  =========
10250       Kubelet API               self, control plane
30000–32767 NodePort Services         self
```

- Moreover, Calico plugin requires specific UDP ports for inter-node and pod communication. So, make sure you enable all UDP traffic between the cluster nodes.

## Bootstrapping a Kubernetes cluster using kubeadm & Vagrant

- Launch VS Code >> Terminal >> Clone the repository having all the neccessary files:

```
git clone <git_repo_url>

cd <cloned_repo_directory>

# Create and Start the VMs
vagrant up

# List all the VMs
vagrant status

# Connect to control plane node
vagrant ssh master-node

# Connect to worker node 01
vagrant ssh worker-node01

# Connect to worker node 02
vagrant ssh worker-node02
```

## Vagrant - Core VM Management Commands

<table style="width:100%">
  <tr>
    <th>Command</th>
    <th>Description</th>
  </tr>
  <tr>
 <tr>
    <td>vagrant up</td>
    <td>Starts and provisions the Vagrant environment. If it's the first time you run it, it will import the base box and create the virtual machine.</td>
  </tr>
 <tr>
    <td>vagrant status</td>
    <td>Outputs the current status of the Vagrant machine(s) (e.g., running, halted, suspended)</td>
  </tr>
 <tr>
    <td>vagrant halt</td>
    <td>Gracefully shuts down the running machine</td>
  </tr>
 <tr>
    <td>vagrant suspend</td>
    <td>Suspends the virtual machine, saving its current state to disk (like hibernating your physical computer)</td>
  </tr>
 <tr>
    <td>vagrant resume</td>
    <td>Resumes a suspended virtual machine, restoring it to the state it was in when suspended</td>
  </tr>
 <tr>
    <td>vagrant destroy</br>vagrant destroy -f</br></td>
    <td>Stops the machine and removes all associated resources, including the virtual disk and network configurations, returning your environment to a clean state</td>
  </tr>
  <tr>
    <td>vagrant box list</td>
    <td>Displays a list of all Vagrant box images installed locally</td>
  </tr>  
</table>
