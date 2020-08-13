There are still outstanding problems we have to solve until Sashimi is truly modular:
### Ability to contribute UI
We're still in the process of researching the best way to do this.

### Upgrading persisted documents (migration)
Sashimi module need a way to update the data/settings that get persisted. One way to do this is to version the settings, then Server can ask Sashimi to upgrade the setting in memory. Sashimi should not know about the concept of databases.

### Contributing well-known variables
We basically have the infrastructure in place, just not used
- https://github.com/OctopusDeploy/OctopusDeploy/pull/6588
- https://github.com/OctopusDeploy/Sashimi/pull/91

### Splitting `IActionHandler`
We need to get more step-related behaviour contributed from Sashimi, this can be currently be done through `IActionHandler`, but this interface is not resolvable on the global scope (and we would need it to be to use them from `Nevermore`). We need to split the metadata/descriptor part of `IActionHandler` to `IDeploymentActionDefinition`. 

It would look something like https://github.com/OctopusDeploy/OctopusDeploy/pull/6594/files

### DeploymentProcess.RelatedDocuments
The deployment process looks at Azure variables on the step to detect where there an account involved (`DeploymentActionExtensions.RequiresAccount()`). To inject this behaviour requires splitting `IActionHandler` as well as using `Nevermore` hooks to implement related documents.

### UI Intellisense for custom script functions
The function names to create accounts/targets is hardcoded in the UI. These need to come from [Sashimi](https://github.com/OctopusDeploy/Sashimi/blob/master/source/Server.Contracts/ServiceMessages/IServiceMessageHandler.cs#L9).

### EndpointResource.CommunicationStyle
We need to change `CommunicationStyle` to a string and replace it with `DeploymentTargetType` so we can add new target types without updating the enum.
