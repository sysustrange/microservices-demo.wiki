# API gateway

With Istio running in the system, exposing the internal services could be easy. Istio has service called `Gateway` and `Virtual Service` can help administrators to expose the internal services. Take the `adservice` as an example, rather than having its original service deploy configuration. An `adservice` virtual service configuration is also needed. Such a configuration is like below:

![](https://raw.githubusercontent.com/sysustrange/microservices-demo/master/img/2-1.png)

Apply this configuration will let the k8s consume this:

```
$ kubectl apply -f adservice.yaml
```

You are supposed to see the output mentioned some changes happened. Then let's try to `curl` the ingress now as if we are reaching `adservice`:

```
curl -I -HHost:adservice.default.svc.cluster.local http://$INGRESS_HOST:$INGRESS_PORT
```

The `-H` option modify what's inside the request. With the host field set to `adservice.default.svc.cluster.local`, gateway can then know that this request should be redirected to the defined port of the adservice. This is what you need when you do not own a functional DNS.

Luckily, you will see this below, means that the request is successfully reached to the adservice but just adservice has no idea about how to handle your `curl`:

 ![](https://raw.githubusercontent.com/sysustrange/microservices-demo/master/img/2-1.png)

For other services, we will just present the proof of work but will skip the exact process we have gone through. All the configures are stored in the GitHub already.


