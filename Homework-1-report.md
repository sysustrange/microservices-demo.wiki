



# Run demo



```bash
git clone git@github.com:sysustrange/microservices-demo.git
brew install kubectl
delete all the previous files

```bash
brew install skaffold
kubectl delete pods --all
docker stop $(docker ps -aq)
docker rm $(docker ps -aq)
docker rmi -f $(docker images -q)
```



Add support for Kubernetes in Docker desktop

![Screen Shot 2020-02-07 at 12.17.40 AM](https://raw.githubusercontent.com/sysustrange/microservices-demo/master/img/1.png)



```bash
kubectl get nodes
```

![Screen Shot 2020-02-07 at 12.17.40 AM](https://raw.githubusercontent.com/sysustrange/microservices-demo/master/img/2.png)



```bash
cd istio-1.4.3
```

![Screen Shot 2020-02-07 at 12.25.53 AM](https://raw.githubusercontent.com/sysustrange/microservices-demo/master/img/4.png)

```bash
export PATH=$PWD/bin:$PATH
```

![Screen Shot 2020-02-07 at 12.26.33 AM](https://raw.githubusercontent.com/sysustrange/microservices-demo/master/img/5.png)

```bash
istioctl version
istioctl manifest generate --set profile=demo | kubectl delete -f -
istioctl manifest apply --set profile=demo
```

![Screen Shot 2020-02-07 at 12.27.21 AM](https://raw.githubusercontent.com/sysustrange/microservices-demo/master/img/6.png)

```bash
kubectl get svc -n istio-system
```
![Screen Shot 2020-02-07 at 12.34.11 AM](https://raw.githubusercontent.com/sysustrange/microservices-demo/master/img/13.png)




```bash
kubectl label namespace default istio-injection=enabled
```



```bash
kubectl apply -f ./istio-manifests
```



```bash
skaffold run
```
![Screen Shot 2020-02-07 at 12.36.06 AM](https://raw.githubusercontent.com/sysustrange/microservices-demo/master/img/7.png)



```
kubectl get pods
```



![Screen Shot 2020-02-07 at 12.55.58 AM](https://raw.githubusercontent.com/sysustrange/microservices-demo/master/img/8.png)

![Screen Shot 2020-02-07 at 12.55.27 AM](https://raw.githubusercontent.com/sysustrange/microservices-demo/master/img/9.png)



```bash
kubectl -n istio-system get service istio-ingressgateway
```



```bash
INGRESS_HOST="$(kubectl -n istio-system get service istio-ingressgateway \
   -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')"
```

```bash
echo "$INGRESS_HOST"
```



![Screen Shot 2020-02-07 at 12.56.16 AM](https://raw.githubusercontent.com/sysustrange/microservices-demo/master/img/10.png)

![Screen Shot 2020-02-07 at 12.56.42 AM](https://raw.githubusercontent.com/sysustrange/microservices-demo/master/img/11.png)



```bash
skaffold delete
```

![Screen Shot 2020-02-07 at 12.33.32 AM](https://raw.githubusercontent.com/sysustrange/microservices-demo/master/img/12.png)





![Screen Shot 2020-02-07 at 12.58.44 AM](https://raw.githubusercontent.com/sysustrange/microservices-demo/master/img/14.png)

![Screen Shot 2020-02-07 at 12.34.57 AM](https://raw.githubusercontent.com/sysustrange/microservices-demo/master/img/15.png)
