Build a Sashimi flavour is about understanding what functionality you want to provide to customers and what hooks server and Calamari have to help you achieve your goal.

Server allows extension of certain data types from within the core model. These types are:
- [Account Types](Account-Types)
- [Deployment Target Types](Deployment-Target-Types)
- [Feed Types](Feed-Types)

A core concept to the deployment pipeline in Octopus is an [Action Handler](Action-Handlers). It is the interface between server and Calamari and is central to anything you that needs to be executed on or on behalf of a target.

If you're moving an existing step to Sashimi, follow this [guide](https://github.com/OctopusDeploy/Sashimi/wiki/Converting-an-Existing-Step)