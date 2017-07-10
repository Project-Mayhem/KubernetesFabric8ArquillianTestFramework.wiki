The following information details the artifacts that comprise the testing environment by which this test harness was developed.
---

# Test Harness Development Environment
## Docker Cluster Management <br>
* [Kubernetes Minikube 0.20.0](https://kubernetes.io/docs/tasks/tools/install-minikube/)
   - kubectl Interface to Kubernetes:\
     sudo curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/darwin/amd64/kubectl

## Host OS
* Baremetal SE Linux, kernel 3.10.0-327.e17.x86_64 GNU/LINUX, arch: x86_64

## Virtual Machine
* [VirtualBox 5.1.22](https://www.virtualbox.org/wiki/Downloads)

## IDE
* [Eclipse Oxygen 4.7.0](http://www.eclipse.org/downloads/packages/release/Oxygen/M2)

## Libraries
* Arquillian
* JBoss
* fabric8
* jdk 1.8

# Instructions for SetUp
Perform the setup in this order:
1. Install VirtualBox
1. Install Kubernetes MiniKube
1. Install Eclipse
