## SpinnakerService CRD

General structure of a sample SpinnakerService manifest file is as follows:

```
apiVersion: spinnaker.io/v1alpha1
kind: SpinnakerService
metadata:
  name: [spinnaker service name]
spec:
  spinnakerConfig:
    configMap:
      name: [configmap name]
  expose:
    type: service
    service:
      type: [kubernetes service type]
      annotations:
        [map of key:value pairs]
      overrides:
        [service name]:
          type: [kubernetes service type]
          annotations:
            [map of key:value pairs]
```

### spec.spinnakerConfig

Holds the reference to a ConfigMap or Secret that contains Spinnaker configuration files coming from Halyard. Only `configMap` is supported now. Example:

```
apiVersion: spinnaker.io/v1alpha1
kind: SpinnakerService
metadata:
  name: spinnaker
spec:
  spinnakerConfig:
    configMap:
      name: spinconfig-v0001
```

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: spinconfig-v001
data:
  config: |
    ...........
  profiles: |
    [service name]: 
      ...........
  serviceSettings: |
    ...........
  files__[filename]: |
    ...........
```

### spec.expose

This section contains configuration for exposing Spinnaker. Currently only the type `service` is supported for exposing Spinnaker using Kubernetes services. Example:

```
  expose:
    type: service
    service:
      type: LoadBalancer
      annotations:
        "service.beta.kubernetes.io/aws-load-balancer-backend-protocol": "http"
      overrides:
        gate:
          type: NodePort
          annotations:
            "service.beta.kubernetes.io/aws-load-balancer-ssl-ports": "80,443"
```

The above configuration will create the following Kubernetes services:

_spin-deck_
```
apiVersion: v1
kind: Service
metadata:
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-backend-protocol: http
  labels:
    app: spin
    cluster: spin-deck
  name: spin-deck
spec:
  ports:
  - name: deck-tcp
    nodePort: 30846
    port: 9000
    protocol: TCP
    targetPort: 9000
  selector:
    app: spin
    cluster: spin-deck
  sessionAffinity: None
  type: LoadBalancer
```

_spin-gate_
```
apiVersion: v1
kind: Service
metadata:
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-backend-protocol: http
    service.beta.kubernetes.io/aws-load-balancer-ssl-ports: 80,443
  labels:
    app: spin
    cluster: spin-gate
  name: spin-gate
spec:
  ports:
  - name: gate-tcp
    nodePort: 30846
    port: 8084
    protocol: TCP
    targetPort: 8084
  selector:
    app: spin
    cluster: spin-gate
  sessionAffinity: None
  type: NodePort
```

* `spec.expose.service.type`: Should match a valid kubernetes service type.
* `spec.expose.service.annotations`: Map containing any annotation to be added to Gate and Deck services.
* `spec.expose.service.overrides`: Map with key: Spinnaker service name (`gate` or `deck`), and value: structure for overriding the service type and specifying extra annotations.
