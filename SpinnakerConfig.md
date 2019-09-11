This is an example ConfigMap that is referenced by SpinnakerService.
Note that the *metadata.name* field in this example should match *spec.spinnakerConfig.configMap.name* on SpinnakerService manifest.

    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: spinconfig-v001
    data:
      config: |
        name: default
        version: 1.15.2
        ...
      profiles: |
        gate:
          default.apiPort: 8085
      serviceSettings: |
        gate:
          artifactId: xxxxx
      files__profiles__rosco__packer__aws-custom.json: |
        {
          "variables": {
            "docker_source_image": "null",
            "docker_target_image": null,
          },
          ...
        }
- `config`: the deployment configuration in the same format as in Halyard. For instance, given the following `~/.hal/config`:
    currentDeployment: default
    deploymentConfigurations:
    - name: default
      version: 1.15.2
      providers:
      ...

The `config` key would contain:

    name: default
    version: 1.15.2
    providers:
    ...
- `profiles`: the content of the local profile files (`~/.hal/<deployment>/profiles/`) by service name, e.g.:
    profiles: |
      gate:
          default.apiPort: 8085
- `serviceSettings`: the content of the service settings file (`~/.hal/<deployment>/service-settings/`) by service name, e.g.:
    serviceSettings: |
      gate:
        artifactId: xxxxx
- `files__<relative path to other file>`: Other supporting files with a path relative to the main deployment. The file path is encoded with `__` as a path separator. This includes other profile files such as a custom packer template in `files__profiles__rosco__packer__aws-custom.json`.
