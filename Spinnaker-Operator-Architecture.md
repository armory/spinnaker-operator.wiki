Operators are software extensions to Kubernetes that make use of [custom resources (CRD)](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/) to manage applications and their components. Operators follow Kubernetes principles, notably the [control loop](https://kubernetes.io/docs/concepts/#kubernetes-control-plane). Spinnaker Operator is deployed to a Kubernetes cluster as a new Deployment:


![](https://cl.ly/9e4e09d6fc04/download/operator-2.png)


Its main components are the Validation Webhook Controller and Reconciler Controller.


## Validation Webhook Controller

The Validation Webhook Controller is used to perform validations and preflight checks before a SpinnakerService manifest file is accepted for processing. This is an example of trying to apply an invalid manifest:


```
    $ k apply -f spinsvc.yaml
    Error from server: error when creating "deploy/spinnaker/examples/basic/spinsvc.yaml": admission webhook "validating.k8s.io" denied the request: SpinnakerService must be unique per namespace
```

Note that Spinnaker Operator needs to be installed cluster wide as opposed to namespace scoped to be able to run its admission controller.


## Reconciler Controller

This controller continuously polls the Kubernetes API server, in order to watch for changes in operator managed resources like SpinnakerService resources, configurations and all running Spinnaker Deployments, for the purpose of making sure that the desired state for Spinnaker matches the current state. 


![](https://cl.ly/dd9e2f5267fd/download/operator-Page-3-2.png)


The Reconciler Controller consists of two main parts:


- **ChangeDetectors**: These are responsible for comparing the desired Spinnaker state with the current state. Desired state is taken from the manifest definitions of `SpinnakerService` and its referenced ConfigMap or Secret, and current state is taken from `Spi``nnakerService` status and running Spinnaker Deployments and Services.


- **Transformers**: These perform 2 types of transformations:
    - Transform Spinnaker configs: Transformers get a chance to make any modifications to config definitions before they are converted to Kubernetes manifests.
    - Transform manifests: After Halyard generates all the manifests for Spinnaker services, transformers get a chance to make any modifications to them before being applied.
