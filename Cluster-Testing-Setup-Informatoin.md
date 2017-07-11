The following information details the artifacts that comprise the testing environment by which this test harness was developed.
---

# COMPONENTS
## Docker Cluster Management <br>
* [Kubernetes Minikube 0.20.0](https://kubernetes.io/docs/tasks/tools/install-minikube/)
* Install the latest kubectl Interface command to Kubernetes: <br>
     $ sudo curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/darwin/amd64/kubectl

## Host OS
* Baremetal [SE Linux, kernel 3.10.0-327.e17.x86_64 GNU/LINUX, arch: x86_64](https://www.nsa.gov/what-we-do/research/selinux/download/)
## Virtual Machine
* [VirtualBox 5.1.22](https://www.virtualbox.org/wiki/Downloads)

## IDE
* [Eclipse Oxygen 4.7.0](http://www.eclipse.org/downloads/packages/release/Oxygen/M2)

## Libraries
* Arquillian
* JBoss
* fabric8
* jdk 1.8

# INSTRUCTIONS FOR SETUP
Perform the setup in this order:
1. Install VirtualBox<br>
1. Install Kubernetes MiniKube<br>
     $ minikube start<br>
       _> Starting local Kubernetes v1.6.4 cluster...<br>_
       _> Starting VM..._<br>
       _> Downloading Minikube ISO_<br>
       _>  90.95 MB / 90.95 MB [==============================================] 100.00% 0s_<br>
       _> Moving files into cluster..._<br>
       _> Setting up certs..._<br>
       _> Starting cluster components..._<br>
       _> Connecting to cluster..._<br>
       _> Setting up kubeconfig..._<br>
       _> Kubectl is now configured to use the cluster_<br>

1. Verify that minikube is running:<br>
     $ kubectl run hello-minikube --image=gcr.io/google_containers/echoserver:1.4 --port=8080<br>
      _> deployment "hello-minikube" created<br>_

     $ kubectl expose deployment hello-minikube --type=NodePort<br>
       _> service "hello-minikube" exposed<br>_

     $ kubectl get pod #To Ensure that the container has been created and is running<br>
       _> NAME                              READY     STATUS    RESTARTS   AGE<br>_
       _> hello-minikube-3383150820-vctvh   1/1       Running   0          13s<br>_

     $ curl $(minikube service hello-minikube --url)<br>
       _> CLIENT VALUES:<br>_
       _> client_address=172.17.0.1<br>_
       _> command=GET<br>_
       _> real path=/<br>_
       _> query=nil<br>_
       _> request_version=1.1<br>_
       _> request_uri=http://192.168.99.100:8080/<br>_
       _> SERVER VALUES:<br>_
       _> server_version=nginx: 1.10.0 - lua: 10001<br>_
       _> HEADERS RECEIVED:<br>_
       _> accept=*/*<br>_
       _> host=192.168.99.100:31398<br>_
       _> user-agent=curl/7.29.0<br>_
       _> BODY:<br>_
       _> -no body in request-<br>_ 

      #To be able to use and call the minikube VM docker daemon from the command line, use the [docker-env](https://docs.docker.com/machine/reference/env/) command in your shell:<br>
      $ eval $(minikube docker-env)<br>
 
      #Now you can run the docker from the command line and it will communicate with the minikube docker deamon:<br>
      $ docker ps <br>
<hr>
     **NOTE:** On Centos 7, docker may report the following error:<br>
        __ Could not read CA certificate "/etc/docker/ca.pem": open /etc/docker/ca.pem: no such file or directory_<br>_
        The fix is to update /etc/sysconfig/docker to ensure that minikube’s environment changes are respected:<br>
              $ vim DOCKER_CERT_PATH=/etc/docker<br>
                > if [ -z "${DOCKER_CERT_PATH}" ]; then<br>
                >   DOCKER_CERT_PATH=/etc/docker<br>
                > fi<br>
<hr>

1.  Verify that Docker is up and listening<br>
     $ docker -H tcp://127.0.0.1:2375 version<br>
         _Client:_<br>
         _Version:         1.12.5_<br>
         _API version:     1.23_<br>
         _Package version: docker-common-1.12.5-14.el7.centos.x86_64_<br>
         _Go version:      go1.7.4_<br>
         _Git commit:      047e51b/1.12.5_<br>
         _Built:           Mon Jan 23 15:35:13 2017_<br>
         _OS/Arch:         linux/amd64_<br>         
         _Cannot connect to the Docker daemon. Is the docker daemon running on this host?_<br>

1. Install Eclipse
