
# History
Operators are a design pattern made public in a 2016 CoreOS [blog](https://www.redhat.com/en/blog/introducing-operators-putting-operational-knowledge-into-software) post.
- Previously this knowledge only resided in the minds of administrators, various combinations of shell scripts or automation software like Ansible

# Operator
[definition](https://operatorhub.io/what-is-an-operator)

> The goal of an Operator is to put operational knowledge into software
- IaC within your Kubernetes cluster
- a Kubernetes-native application: a single object that only exposes the knobs that make sense for the application
  - With Operators you can stop treating an application as a collection of primitives like Pods, Deployments, Services or ConfigMaps
- a custom form of k8s `Controllers`

Operators implement and automate common Day-1 (installation, configuration, etc) and Day-2 (re-configuration, update, backup, failover, restore, etc.) activities in a piece of software running inside your Kubernetes cluster. 


https://operatorhub.io/
