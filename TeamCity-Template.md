A template has been provided in TeamCity for the Sashimi based modules.

Jump to the bottom to go straight to instructions on setting up for a new repository and skip learning about the setup.

## General structure

All Sashimi-related builds live under the Sashimi Group project.
The Sashimi build has the contracts and any WIP flavours that haven’t been moved out yet.
A Calamari flavour that has been separated to its own repository has the name `Sashimi.XYZ`. Examples include `Sashimi.Terraform` or `Sashimi.AzureServiceFabric`.
There’s a [template project](https://build.octopushq.com/project.html?projectId=OctopusDeploy_LIbraries_Sashimi_SashimiWOnlyNet452Template&tab=projectOverview&branch_OctopusDeploy_LIbraries_Sashimi=%3Cdefault%3E) you can use to create builds for new Calamari flavours. This assumes the .Net Full Framework Calamari builds sit in a `netfx` folder. When we start to separate those into `net40` and `net452` folders, we’ll need to use a new template instead.

The structure of the project looks like what we have for Calamari, with test builds grouped under `Mono`/`NetFx`/`NetCore`.
![image](https://user-images.githubusercontent.com/2888279/89967002-b4369280-dc93-11ea-907c-42c6d475041b.png)


### Build Artifacts
The Sashimi Build generates Calamari artifacts inside runtime subfolders. There’s only one version of Sashimi (it’s always `NetCore`, since it runs inside Octopus Server). 

This means Calamari tests are run on the runtime that matches the Calamari binaries, whereas Sashimi tests are run on `NetCore`, invoking the right Calamari runtime out of process.

![image](https://user-images.githubusercontent.com/2888279/89971925-e1893d80-dc9f-11ea-8443-24ac8dddac32.png)

### Build Configuration Templates
The build configurations are driven by these templates, which specify which platform and tests to run.

![image](https://user-images.githubusercontent.com/2888279/89972000-15646300-dca0-11ea-806d-a22976caa18a.png)

The dotnet_runtime parameter is one of `netfx`/`win-x64`/`linux-x64`/`osx-x64`/`linux-arm`/`linux-arm64` to match the Sashimi build

![image](https://user-images.githubusercontent.com/2888279/89972073-3fb62080-dca0-11ea-8c6e-9c7e4fcb7fa0.png)

This chooses the right Calamari tests and binaries to extract from the zip files

![image](https://user-images.githubusercontent.com/2888279/89972141-63796680-dca0-11ea-98c1-b80f1dc3f175.png)

The Sashimi and Calamari tests are run in 2 separate steps

![image](https://user-images.githubusercontent.com/2888279/89972172-75f3a000-dca0-11ea-981f-f3939f7a9c5c.png)

### Test runtime groups
The groups are `Mono`, `NetCore` and `Windows NetFx`. They override the `dotnet_runtime` and the test case filter parameters for the whole group. The `NetCore` group defaults to Linux, with the Windows and Mac builds overriding the runtime again. Note that Windows 2012 doesn't support `NetCore`, so it doesn't run the Sashimi tests.

![image](https://user-images.githubusercontent.com/2888279/89972241-ab988900-dca0-11ea-8e68-807f0653528d.png)

### Setting up a new build for a new repository
Follow these instructions to set up builds for a new Sashimi repo, using `AzureWebApp` as an example:
1. Once repo is created, copy the [template](https://build.octopushq.com/admin/editProject.html?projectId=OctopusDeploy_LIbraries_Sashimi_SashimiWOnlyNet452Template) and name it `Sashimi.AzureWebApp`
1. Change the “CalamariFlavour” [parameter](https://build.octopushq.com/admin/editProject.html?projectId=OctopusDeploy_LIbraries_Sashimi_SashimiWOnlyNet452Template&tab=projectParams) to `AzureWebApp` - this sets the repository & packages
1. For flavours that only run on certain platforms, delete the ones that are not applicable (`Mono`/`Linux`/`Windows`) (WebApp only runs on Windows, so delete the `Mono` and `Netcore` projects, also delete the Windows 2008 build configuration since it only runs `net40`)
1. Delete any references to the deleted projects in the [Chain: Build and test and publish to Feedz.io](https://build.octopushq.com/admin/editDependencies.html?id=buildType:OctopusDeploy_LIbraries_Sashimi_SashimiWOnlyNet452Template_ChainBuildAndTestAndPublishToFeedzIo) build

Note: you shouldn’t need to change parameters on the individual build configurations often, most of the parameters are specified on the project that contains the group of similar build configurations
