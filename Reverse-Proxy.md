
#### Nginx reverse proxy

We use a Nginx proxy behind an Ingress which allows web browsers to connect to games to receive the game state. More info can be found at the links [here](google-cloud). The reverse proxy provides a way to securely access the [Flusk service](flusk-microservice) described in out [Game pod](game).

```
http {
    resolver 10.0.0.10;
    server {
        listen 80;
        location ~^/game/([0-9]+)/? {
            proxy_pass "http://game-$1.default.svc.cluster.local";
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "Upgrade";
        }
    }
}

events {
}
```

The Nginx configurations works as follows:
- each game is exposed to the internal network through Kube services, each having the host name `http://game-<game-id>.default.svc.cluster.local` in the specific routing tables
- when a request arrives at the `/game/<id>` resource the proxy pass to arrive at the correct pod is received
- the rest of the configuration requests upgrade in order to use the WebSockets protocol(which we use with the Socket.IO API)

#### Ingress

We have a simple Ingress configuration that sends all the requests to the Nginx reverse proxy. The reverse proxy is exposed to the external network. Our configuration is identical to the single back-end on in the Ingress documentation for Kubernetes.

```
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: aimmo-ingress
spec:
  backend:
    serviceName: aimmo-reverse-proxy
    servicePort: 80
```

#### Useful links
- [Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Nginx](https://www.nginx.com/resources/admin-guide/reverse-proxy/)
- [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Detailed networking](https://www.youtube.com/watch?v=SQ-ZF5oHm6w&list=PL7bmigfV0EqQiYdh9z_NSPrhwAww9siwg)
