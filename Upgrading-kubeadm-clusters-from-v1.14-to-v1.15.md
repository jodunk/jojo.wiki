# Upgrading kubeadm clusters from v1.14 to v1.15

## Determine which version to upgrade to

#### Find the latest stable 1.15 version:
    apt update
    apt-cache policy kubeadm

** find the latest 1.15 version in the list
** it should look like 1.15.x-00, where x is the latest patch

## Upgrade the first control plane node

1. Upgrade the first control plane node
On your first control plane node, upgrade kubeadm:

#### replace x in 1.15.x-00 with the latest patch version
    apt-mark unhold kubeadm && \
    apt-get update && apt-get install -y kubeadm=1.15.0-00 && \
    apt-mark hold kubeadm

#### Verify that the download works and has the expected version:
    kubeadm version 

*On the *control plane node*, run:
sudo kubeadm upgrade plan

3. Choose a version to upgrade to, and run the appropriate command. 

#### You can now apply the upgrade by executing the following command:
    kubeadm upgrade apply v1.15.0

4.  Manually upgrade your CNI provider plugin.


5. Upgrade the kubelet and kubectl on the control plane node:

#### eplace x in 1.15.x-00 with the latest patch version 
    apt-mark unhold kubelet kubectl && \
    apt-get update && apt-get install -y kubelet=1.15.0-00 kubectl=1.15.0-00 && \
    apt-mark hold kubelet kubectl

#### Restart the kubelet
    sudo systemctl restart kubelet

### Upgrade additional control plane nodes
#### Same as the first control plane node but use:
    sudo kubeadm upgrade node

##### instead of:
    sudo kubeadm upgrade apply
*Also sudo kubeadm upgrade plan is not needed.*

## Upgrade worker nodes
1. Upgrade kubeadm on all worker nodes:
#### replace x in 1.15.x-00 with the latest patch version
    apt-mark unhold kubeadm && \
    apt-get update && apt-get install -y kubeadm=1.15.0-00 && \
    apt-mark hold kubeadm

### Upgrade the kubelet configuration
#### Call the following command:
    sudo kubeadm upgrade node

### Upgrade kubelet and kubectl
#### Upgrade the Kubernetes package version by running the Linux package manager for your distribution:
    apt-mark unhold kubelet kubectl && \
    apt-get update && apt-get install -y kubelet=1.15.0-00 kubectl=1.15.0-00 && \
    apt-mark hold kubelet kubectl

#### Restart the kubelet
    sudo systemctl restart kubelet