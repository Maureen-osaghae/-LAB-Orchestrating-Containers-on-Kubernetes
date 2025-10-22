# -LAB-Orchestrating-Containers-on-Kubernetes
In this lab, we start exploring how to orchestrate containers on Kubernetes with the Kubernetes API.

## Configure your AWS CLI

**Identify the control-plane and worker node servers**

    aws ec2 describe-instances --query "Reservations[*].Instances[?State.Name=='running'].{InstanceId:InstanceId, Name:Tags[?Key=='Name']|[0].Value}"

<img width="743" height="238" alt="image" src="https://github.com/user-attachments/assets/045a70fb-5d39-4032-8475-3de690b30b49" />


This will indicate which instance ID represents the control-plane server, and which represents the worker node server.

With that information, let’s jump into both:

   #ssh into my instances
    aws ec2-instance-connect ssh --instance-id "i-07564be187db1ab77" --os-user ubuntu
    aws ec2-instance-connect ssh --instance-id "i-02b10a9f06d5647fe" --os-user ubunt

 Make sure to properly label your terminal windows/tabs to keep track of which is which.

 Finish setting up the control-plane server

    sudo kubeadm init --pod-network-cidr=192.168.0.0/16 --cri-socket=unix:///run/containerd/containerd.sock && \
    sudo mkdir -p $HOME/.kube && \
    sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config && \
    sudo chown $(id -u):$(id -g) $HOME/.kube/config


Give it a few seconds to execute.

Finish setting up the worker node server
Using the output from the kubeadm init command, run that in the worker node server.

It will look something like this, but it will have different tokens:

    sudo kubeadm join 10.10.10.48:6443 --token eiys0r.g60m9x4nhamrujh8 \
        --discovery-token-ca-cert-hash sha256:52dfb1bec3233eb6200ce8e1eb8057df01856d4cf95d294535689a1fc5066336

Apply the CNI

To get our nodes in a ready state, we can now run (from the control-plane):

    kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/tigera-operator.yaml && \
    kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/custom-resources.yaml
    
