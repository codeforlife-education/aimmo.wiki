# NGINX Controller Ingress Setup

**Note: This should only be done once only. The only time when a new setup might be required is when you reset the cluster to a fresh state or delete the relevant pods, services & deployments.**

In order to deploy our ingress correctly with a specific nginx controller used in google cloud platform, we need to create several services. All of these up to date instructions can be found [**here**](https://github.com/kubernetes/ingress-nginx/blob/master/deploy/README.md). 

For the sake of correct version control, we have saved the yaml files at the time of setup in the repository `ocadotechnology/codeforlife-deploy-appengine` at the path `./clusters_setup/ingress_nginx`.

To set up from scratch do the following:
* Install gcloud locally. This is usually done by the following command: `pip install google-cloud`. At the time of writing the version is `0.32.0`.
* Authenticate accordingly. You can read up on this [**here**](https://cloud.google.com/appengine/docs/standard/python/oauth/). Usually the following should work: `gcloud auth login`
* `kubectl apply -f` should now be used on the following files:
    * `namespace.yaml`, `default-backend.yaml`, `configmap.yaml`, `tcp-services-configmap.yaml`, `udp-services-configmap.yaml`. 
* Now install no RBAC roles by doing the same on `without-rbac.yaml`.
* And finally GCE specific settings and patches:
    * Run `kubectl patch deployment -n ingress-nginx nginx-ingress-controller --type='json'` on `publish-service-patch.yaml`
    * `kubectl apply -f` on `service.yaml` and `patch-service-without-rbac.yaml`