# Kubernetes-project
my first Kubernetes Pod -nginx image 
kubectl get pods
kubectl run my-first-pod --image=nginx
kubectl get pods
kubectl describe pod my-first-pod
kubectl expose pod my-first-pod --type=NodePort --port=80
kubectl get svc

### Result

Status: Running
Image: nginx
IP: 192.168.0.93
Ready: True
