# -LAB-Orchestrating-Containers-on-Kubernetes
In this lab, we start exploring how to orchestrate containers on Kubernetes with the Kubernetes API.

## Configure your AWS CLI

**Identify the control-plane and worker node servers**

    aws ec2 describe-instances --query "Reservations[*].Instances[?State.Name=='running'].{InstanceId:InstanceId, Name:Tags[?Key=='Name']|[0].Value}"

<img width="766" height="199" alt="image" src="https://github.com/user-attachments/assets/c265ffbd-8a80-4701-9034-d88f8aadc2ac" />


This will indicate which instance ID represents the control-plane server, and which represents the worker node server.

With that information, let’s jump into both:

   #ssh into my instances
    aws ec2-instance-connect ssh --instance-id "i-07564be187db1ab77" --os-user ubuntu
    aws ec2-instance-connect ssh --instance-id "i-02b10a9f06d5647fe" --os-user ubunt

 Make sure to properly label your terminal windows/tabs to keep track of which is which.

 Finish setting up the control-plane server

    sudo kubeadm init --pod-network-cidr=192.168.0.0/16 --cri-socket=unix:///run/containerd/containerd.sock && \
    sudo mkdir -p $HOME/.kube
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


use the command just incase you miss the initial join command

        kubeadm token create --print-join-command

From the control-plane server, verify that it’s all working: (if it still says NotReady, give it about a minute)

  <img width="467" height="131" alt="image" src="https://github.com/user-attachments/assets/ee430f63-590e-4958-b537-15495fe45453" />

  # Listing resources available in our cluster
If you’d like, you can set up an alias like this so that you don’t have to type kubectl every time:

        alias k=kubectl

Then, type:

This will list all of the resources available in our cluster.

# Create a deployment
On the control-plane server, lets create a deployment.yaml:

        k api-resources
      





    
