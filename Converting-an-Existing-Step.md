It’s usually quite easy to convert an existing step to the new Sashimi world. Just follow these simple instructions:
1. Create a new repository called `Sashimi.XYZ` where `XYZ` is the Calamari flavour like `AzureServiceFabric`
1. Copy the project structure from an existing repo (Like `Sashimi.Terraform`)
1. Rename the solution file to `XYZ.sln` and adjust the name spaces in all of the `.csproj` files

You should end up with something like this:
![image](https://user-images.githubusercontent.com/2888279/89973522-e223d300-dca3-11ea-8c1d-10dd60c55194.png)

### Sashimi Side
1. Copy the `Actionhandler` and associated files from Server
1. Create a commit so it’s easy to track changes made by the conversion process
1. Make the `ActionHandler` compile: (replace `ControlledFailureException` with `ControlledActionFailedException`)

### Calamari Side
1. Copy all necessary files from the Calamari repository
1. Create a commit so it’s easy to track changes made by the conversion process
1. In the Calamari command, identify new `IBehaviour`’s that you need by comparing the conventions with the framework behaviours in `PipelineCommand`
1. Change the `Convention`’s to the corresponding behaviours depending on where they should hook in. The conversion should consist of basically method signature changes. Return `this.CompletedTask()` at the end of the `Execute()` method in each `Behaviour` (this is important for compatibility across dotnet versions)
1. If the command takes in command line arguments, grab them from variables instead
1. Write tests in the Sashimi test project, this will test the interaction between the action handler and Calamari. Fallback to testing from Calamari if this is not possible
