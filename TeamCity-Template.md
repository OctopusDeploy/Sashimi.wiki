A template has been provided in TeamCity for the Sashimi based modules.

Jump here to skip learning about the setup and go straight to instructions on setting up for a new repository.
General structure

All Sashimi-related builds live under the Sashimi Group project.
The Sashimi build has the contracts and any WIP flavours that haven’t been moved out yet.
A Calamari flavour that has been separated to its own repository has the name Sashimi.XYZ. An example is Sashimi.Terraform
There’s a [template project](https://build.octopushq.com/project.html?projectId=OctopusDeploy_LIbraries_Sashimi_SashimiWOnlyNet452Template&tab=projectOverview&branch_OctopusDeploy_LIbraries_Sashimi=%3Cdefault%3E) you can use to create builds for new Calamari flavours. This assumes the .Net Full Framework Calamari builds sit in a netfx folder. When we start to separate those into net40 and net452 folders, we’ll need to use this template instead.

The structure of the project looks like what we have for Calamari, with test builds grouped under Mono/NetFx/NetCore.
![image](https://user-images.githubusercontent.com/2888279/89967002-b4369280-dc93-11ea-907c-42c6d475041b.png)


Build Artifacts
The Sashimi Build generates Calamari artifacts inside runtime subfolders. There’s only one version of Sashimi (it’s always NetCore, since it runs inside Octopus Server). 

This means Calamari tests are run on the runtime that matches the Calamari binaries, whereas Sashimi tests are run on NetCore, invoking the right Calamari runtime out of process.




Build Configuration Templates
The build configurations are driven by these templates, which specify which platform and tests to run.

The dotnet_runtime parameter is one of netfx;win-x64;linux-x64;osx-x64;linux-arm;linux-arm64 to match the Sashimi build

This chooses the right Calamari tests and binaries to extract from the zip files


The Sashimi and Calamari tests are run in 2 separate steps

Test runtime groups
The groups are Mono, NetCore and Windows NetFx. They override the dotnet_runtime and the test case filter parameters for the whole group. The NetCore group defaults to Linux, with the Windows and Mac builds overriding the runtime again.

Setting up a new build for a new repository
Follow these instructions to set up builds for a new Sashimi repo, using AzureWebApp as an example:
Once repo is created, copy the template and name it Sashimi.AzureWebApp
Change the “CalamariFlavour” parameter to AzureWebApp - this sets the repo & packages
For flavours that only run on certain platforms, delete the ones that are not applicable (Mono/Linux/Windows) 
WebApp only runs on Windows, so delete the Mono and Netcore projects, also delete the Windows 2008 build configuration since it only runs net40
Delete any references to the deleted projects in the Chain: Build and test and publish to Feedz.io build
If your don’t have Calamari tests, then go to the DotNet and Mono build templates, and disable the CalamariTests build dependency (the one that copies into CalamariTests) as well as the Run Calamari Tests step

Note: you shouldn’t need to change parameters on the individual build configurations often, most of the parameters are specified on the project that contains the group of similar build configurations
