There are still outstanding problems we have to solve until Sashimi is truly modular:
### Ability to contribute UI

### Upgrading persisted documents (migration)

### Contributing well-known variables
We basically have the infrastructure in place, just not used
- https://github.com/OctopusDeploy/OctopusDeploy/pull/6588
- https://github.com/OctopusDeploy/Sashimi/pull/91

### Splitting `IActionHandler`
We need to get more step-related behaviour contributed from Sashimi, this can be currently be done through `IActionHandler`, but this interface is not resolvable on the global scope (and we would need it to be to use them from `Nevermore`). We need to split the metadata/descriptor part of `IActionHandler` to `IDeploymentActionDefinition`. 

It would look something like https://github.com/OctopusDeploy/OctopusDeploy/pull/6594/files