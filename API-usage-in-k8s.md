1. Copy the client-certificate-data, client-key-data and the certificate-authority-data from the kube config file.
```
less  ̃/.kube/config
export client=$(grep client-cert  ̃/.kube/config |cut -d" " -f 6)
export key=$(grep client-key-data  ̃/.kube/config |cut -d " " -f 6)
export auth=$(grep certificate-authority-data  ̃/.kube/config |cut -d " " -f 6)
```

2. Pull the API server URL from the config file. 

`kubectl config view |grep server`

3. User the curl command

`curl --cert ./client.pem --key ./client-key.pem --cacert ./ca.pem https://k8smaster:6443/api/v1/pods`
