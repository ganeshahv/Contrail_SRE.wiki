## Problem-1

```
ubuntu@ip-172-31-32-211:~$ kubectl get nodes -o wide
Unable to connect to the server: x509: certificate signed by unknown authority (possibly because of "crypto/rsa: verification error" while trying to verify candidate authority certificate "kubernetes")
```
### Soln
```
kubeadm reset
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
sudo chmod 777 $HOME/.kube/config
export KUBECONFIG=/etc/kubernetes/kubelet.conf
export KUBECONFIG=/home/ubuntu/.kube/config
kubectl get nodes
```

## Problem-2

PersistentVolume and PersistentVolumeClaim stuck in `Terminating` state

```
ubuntu@ip-172-31-32-211:~$ kubectl get pv
NAME      CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS        CLAIM             STORAGECLASS   REASON   AGE
10gpv01   10Gi       RWO            Retain           Terminating   default/myclaim                           5h55m
pvvol-1   1Gi        RWX            Retain           Available                                               65m
ubuntu@ip-172-31-32-211:~$ kubectl get pvc
NAME      STATUS        VOLUME    CAPACITY   ACCESS MODES   STORAGECLASS   AGE
myclaim   Terminating   10gpv01   10Gi       RWO                           5h39m
```
### Soln
Edit the pv and the pvc resource and delete the finalizers stanza. Finalizers are arbitrary string values, that when present ensure that a hard delete of a resource is not possible while they exist.

```
ubuntu@ip-172-31-32-211:~$ kubectl edit pv 10gpv01
persistentvolume/10gpv01 edited
ubuntu@ip-172-31-32-211:~$ kubectl edit pvc myclaim
persistentvolumeclaim/myclaim edited
```

