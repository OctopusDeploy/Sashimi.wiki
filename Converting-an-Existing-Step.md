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

### Testing the Step End-to-End
For end-to-end testing of the action handlers and command, we leverage [ActionHandlerTestBuilder](https://github.com/OctopusDeploy/Sashimi/blob/master/source/Sashimi.Tests.Shared/Server/ActionHandlerTestBuilder.cs). This will invoke Calamari out-of-process on Teamcity and run in-process locally by default. You can override this by setting the environment variables in [TestCalamariCommandBuilder](https://github.com/OctopusDeploy/Sashimi/blob/a773efd888f01e1cc14435883c3ca764f1ef4a61/source/Sashimi.Tests.Shared/Server/TestCalamariCommandBuilder.cs).

You call `ActionHandlerTestBuilder` like this: 
```
ActionHandlerTestBuilder.CreateAsync<THandler, TProgram>()
   .WithArrange(context =>
   {
      context.Variables.Add(SpecialVariables.Action.AzureResourceGroup.ResourceGroupDeploymentMode, "Complete");
      ...
   })
   .Execute();
```

Examples can be found [here](https://github.com/OctopusDeploy/Sashimi.AzureResourceGroup/blob/main/source/Sashimi.Tests/AzureResourceGroupActionHandlerFixture.cs#L64) and [here](https://github.com/OctopusDeploy/Sashimi.AzureWebApp/blob/main/source/Sashimi.Tests/DeployAzureWebCommandFixture.cs#L100).

### Things to Watch Out For

- Don't bump versions of libraries/dependencies during the move, any version changes should be done intentionally as they can easily cause regressions
- It's imperative that you understand how the technology (like Azure Cloud Service) for the step works when converting, otherwise you won't know how to test for regressions.
- Invest the time to set up environments to regression test all configurations, otherwise it'll come back to bite you (SF + Azure AD)
- Sanity check Calamari package contents to ensure we haven't missed including 3rd party tools (like F#)
- When adding tests (existing coverage is likely to be minimal, remember to:
  - Cover negative cases as well as positive cases (failing at the right time is also important)
  - Consider whether you need to test re-deployments/upgrades vs new deployments