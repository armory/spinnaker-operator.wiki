# SpinnakerService CRD
The following example shows the general structure of a manifest file for SpinnakerService:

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

**spec.spinnakerConfig**
Reference to a ConfigMap or Secret that contains Spinnaker configuration files coming from Halyard. Only `configMap` is currently supported. Documentation of this ConfigMap can be found [here](http://./spinnakerconfig).

**spec.expose**
This section contains configuration for exposing Spinnaker. 


- `spec.expose.type`: How Spinnaker will be exposed. Only `service` is currently supported for using Kubernetes services.
- `spec.expose.service.type`: Should match a valid kubernetes service type (i.e. `LoadBalancer`, `NodePort`, `ClusterIP`.
- `spec.expose.service.annotations`: Map containing any annotation to be added to Gate (API) and Deck (UI) services.
- `spec.expose.service.overrides`: Map with key: Spinnaker service name (`gate` or `deck`), and value: structure for overriding the service type and specifying extra annotations. By default, all services will receive the same annotations. You can override annotations for a Deck (UI) or Gate (API) services.


## Examples

**Minimal valid SpinnakerService**

    apiVersion: spinnaker.io/v1alpha1
    kind: SpinnakerService
    metadata:
      name: spinnaker
    spec:
      spinnakerConfig:
        configMap:
          name: spinconfig-v001

**Exposing Spinnaker with LoadBalancer services**

    apiVersion: spinnaker.io/v1alpha1
    kind: SpinnakerService
    metadata:
      name: spinnaker
    spec:
      spinnakerConfig:
        configMap:
          name: spinconfig-v001
      expose:
        type: service
        service:
          type: LoadBalancer
          annotations:
            "service.beta.kubernetes.io/aws-load-balancer-backend-protocol": "http"
            "service.beta.kubernetes.io/aws-load-balancer-ssl-ports": "80,443"
            "service.beta.kubernetes.io/aws-load-balancer-ssl-cert": "arn:aws:acm:us-west-2:xxxxxxxxxxxx:certificate/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"

Above manifest file will generate these two services:

*spin-deck*

    apiVersion: v1
    kind: Service
    metadata:
      annotations:
        service.beta.kubernetes.io/aws-load-balancer-backend-protocol: http
        service.beta.kubernetes.io/aws-load-balancer-ssl-ports: 80,443
        service.beta.kubernetes.io/aws-load-balancer-ssl-cert": arn:aws:acm:us-west-2:xxxxxxxxxxxx:certificate/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
      labels:
        app: spin
        cluster: spin-deck
      name: spin-deck
    spec:
      ports:
      - name: deck-tcp
        nodePort: xxxxx
        port: 9000
        protocol: TCP
        targetPort: 9000
      selector:
        app: spin
        cluster: spin-deck
      sessionAffinity: None
      type: LoadBalancer

*spin-gate*

    apiVersion: v1
    kind: Service
    metadata:
      annotations:
        service.beta.kubernetes.io/aws-load-balancer-backend-protocol: http
        service.beta.kubernetes.io/aws-load-balancer-ssl-ports: 80,443
        service.beta.kubernetes.io/aws-load-balancer-ssl-cert": arn:aws:acm:us-west-2:xxxxxxxxxxxx:certificate/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
      labels:
        app: spin
        cluster: spin-gate
      name: spin-gate
    spec:
      ports:
      - name: gate-tcp
        nodePort: xxxxx
        port: 8084
        protocol: TCP
        targetPort: 8084
      selector:
        app: spin
        cluster: spin-gate
      sessionAffinity: None
      type: LoadBalancer

**Exposing Spinnaker, different service types for Deck (UI) and Gate (API)**

    apiVersion: spinnaker.io/v1alpha1
    kind: SpinnakerService
    metadata:
      name: spinnaker
    spec:
      spinnakerConfig:
        configMap:
          name: spinconfig-v001
      expose:
        type: service
        service:
          type: LoadBalancer
          annotations:
            "service.beta.kubernetes.io/aws-load-balancer-backend-protocol": "http"
            "service.beta.kubernetes.io/aws-load-balancer-ssl-ports": "80,443"
            "service.beta.kubernetes.io/aws-load-balancer-ssl-cert": "arn:aws:acm:us-west-2:xxxxxxxxxxxx:certificate/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
          overrides:
            gate:
              type: NodePort

Above manifest file will generate these two services:

*spin-deck*

    apiVersion: v1
    kind: Service
    metadata:
      annotations:
        service.beta.kubernetes.io/aws-load-balancer-backend-protocol: http
        service.beta.kubernetes.io/aws-load-balancer-ssl-ports: 80,443
        service.beta.kubernetes.io/aws-load-balancer-ssl-cert": arn:aws:acm:us-west-2:xxxxxxxxxxxx:certificate/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
      labels:
        app: spin
        cluster: spin-deck
      name: spin-deck
    spec:
      ports:
      - name: deck-tcp
        nodePort: xxxxx
        port: 9000
        protocol: TCP
        targetPort: 9000
      selector:
        app: spin
        cluster: spin-deck
      sessionAffinity: None
      type: LoadBalancer

*spin-gate*

    apiVersion: v1
    kind: Service
    metadata:
      annotations:
        service.beta.kubernetes.io/aws-load-balancer-backend-protocol: http
        service.beta.kubernetes.io/aws-load-balancer-ssl-ports: 80,443
        service.beta.kubernetes.io/aws-load-balancer-ssl-cert": arn:aws:acm:us-west-2:xxxxxxxxxxxx:certificate/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
      labels:
        app: spin
        cluster: spin-gate
      name: spin-gate
    spec:
      ports:
      - name: gate-tcp
        nodePort: xxxxx
        port: 8084
        protocol: TCP
        targetPort: 8084
      selector:
        app: spin
        cluster: spin-gate
      sessionAffinity: None
      type: NodePort

**Exposing Spinnaker, different annotations for Deck (UI) and Gate (API)**

    apiVersion: spinnaker.io/v1alpha1
    kind: SpinnakerService
    metadata:
      name: spinnaker
    spec:
      spinnakerConfig:
        configMap:
          name: spinconfig-v001
      expose:
        type: service
        service:
          type: LoadBalancer
          annotations:
            "service.beta.kubernetes.io/aws-load-balancer-backend-protocol": "http"
            "service.beta.kubernetes.io/aws-load-balancer-ssl-ports": "80,443"
            "service.beta.kubernetes.io/aws-load-balancer-ssl-cert": "arn:aws:acm:us-west-2:xxxxxxxxxxxx:certificate/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
          overrides:
            gate:
              annotations:
                "service.beta.kubernetes.io/aws-load-balancer-internal": "true"

Above manifest file will generate these two services:

*spin-deck*

    apiVersion: v1
    kind: Service
    metadata:
      annotations:
        service.beta.kubernetes.io/aws-load-balancer-backend-protocol: http
        service.beta.kubernetes.io/aws-load-balancer-ssl-ports: 80,443
        service.beta.kubernetes.io/aws-load-balancer-ssl-cert": arn:aws:acm:us-west-2:xxxxxxxxxxxx:certificate/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
      labels:
        app: spin
        cluster: spin-deck
      name: spin-deck
    spec:
      ports:
      - name: deck-tcp
        nodePort: xxxxx
        port: 9000
        protocol: TCP
        targetPort: 9000
      selector:
        app: spin
        cluster: spin-deck
      sessionAffinity: None
      type: LoadBalancer

*spin-gate*

    apiVersion: v1
    kind: Service
    metadata:
      annotations:
        service.beta.kubernetes.io/aws-load-balancer-backend-protocol: http
        service.beta.kubernetes.io/aws-load-balancer-ssl-ports: 80,443
        service.beta.kubernetes.io/aws-load-balancer-ssl-cert": arn:aws:acm:us-west-2:xxxxxxxxxxxx:certificate/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
        service.beta.kubernetes.io/aws-load-balancer-internal: true
      labels:
        app: spin
        cluster: spin-gate
      name: spin-gate
    spec:
      ports:
      - name: gate-tcp
        nodePort: xxxxx
        port: 8084
        protocol: TCP
        targetPort: 8084
      selector:
        app: spin
        cluster: spin-gate
      sessionAffinity: None
      type: Loadbalancer
