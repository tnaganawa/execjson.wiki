- on Centos7

````
$ sudo yum install kubernetes etcd

modify apiserver file:
 /etc/kubernetes/apiserver
 KUBE_ADMISSION_CONTROL=""

$ for SERVICES in etcd kube-apiserver kube-controller-manager kube-scheduler kubelet.service; do sudo systemctl restart $SERVICES; done

(get pod file from github repo, then type this)
$ sudo kubectl create -f pod.yaml

(to terminate pod, type this)
$ sudo kubectl delete pod execjson-containers

[debug commands]
$ sudo kubectl get pods
$ sudo kubectl describe pod execjson-containers
$ sudo kubectl exec -it execjson-containers -c execjson-container /bin/bash
$ sudo kubectl logs -f execjson-containers execjson-container
````