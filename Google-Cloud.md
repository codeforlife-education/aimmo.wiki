Useful links on Kubernetes, Docker and Containers in general:
- [Containers and Cloud general information](https://www.youtube.com/watch?v=EnJ7qX9fkcU&list=PL7bmigfV0EqTCJP9O1xtnxwdjxo4CztA-)
- [Docker Overview](https://docs.docker.com/get-started/)
- [Kubernetes Overview](https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/)
- [Google Cloud Overview](https://cloud.google.com/sdk/gcloud/)
- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/pod-overview/)
- [Replication Controllers](https://kubernetes.io/docs/concepts/workloads/controllers/replicationcontroller/)
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/replicationcontroller/)

Reverse Proxies
- [Serivices](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Nginx](https://www.nginx.com/resources/admin-guide/reverse-proxy/)
- [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Detailed networking](https://www.youtube.com/watch?v=SQ-ZF5oHm6w&list=PL7bmigfV0EqQiYdh9z_NSPrhwAww9siwg)

Cheat sheets:
- [Kubernetes Cheat Sheet](https://kubernetes.io/docs/user-guide/kubectl-cheatsheet/)
- [Google Cloud Cheat Sheet](https://gist.github.com/pydevops/cfd1be52b5257be9c0b8cde6cea5472a)
- [Docker Cheat Sheet](https://github.com/wsargent/docker-cheat-sheet)
- [Dockerfile reference](https://docs.docker.com/engine/reference/builder/#cmd)

***

Install GCloud SDK:

`> export CLOUD_SDK_REPO="cloud-sdk-$(lsb_release -c -s)"`

`> echo "deb http://packages.cloud.google.com/apt $CLOUD_SDK_REPO main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list`

`> curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -`

`> sudo apt-get update && sudo apt-get install google-cloud-sdk`

***

Setup project:

`> gcloud auth login`

`> gcloud container clusters get-credentials dev     --zone europe-west1-b --project decent-digit-629`

***

See kubernates dashboard:

`> kubectl proxy`

To see the Kubernates dashboard at:
  http://127.0.0.1:8000/ui

***

Kubectl cheat sheet:
 https://kubernetes.io/docs/user-guide/kubectl-cheatsheet/

***

Some kubectl useful commands:
* see pods: `> kubectl get pods`
* see configuration: `> kubectl config view`
* ssh into pod's container: `> kubectl exec -it <pod-name> -- /bin/bash`
* see pod's log: `> kubectl logs <pod-name>`

