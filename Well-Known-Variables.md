Within Octopus server's code there has long been a concept of `SpecialVariables`. These variables essentially define the list of values that can be passed through the variable collections from server to Calamari.

In the past these variables have been defined in Octopus.Core, and that worked while it was monolithic and understood everything about every supported step. However, as code is made modular and moved out to Sashimi repositories these variables must move and are known as "well known variables".

The convention we use is to create a similar class in the root level of the Sashimi project in the repository (read more about [folder structure](Folder-Structure)). This class is prefixed with the Sashimi flavours name, e.g. [TerraformSpecialVariables.cs](https://github.com/OctopusDeploy/Sashimi.Terraform/blob/main/source/Sashimi/TerraformSpecialVariables.cs)

