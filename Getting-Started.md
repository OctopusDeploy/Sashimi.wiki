Build a Sashimi flavour is about understanding what functionality you want to provide to customers and what hooks server and Calamari have to help you achieve your goal.

Server allows extension of certain data types from within the core model. These types are:
- [Account Types](Account-Types)
- [Deployment Target Types](Deployment-Target-Types)
- [Feed Types](Feed-Types)

A core concept to the deployment pipeline in Octopus is an [ActionHandler](https://github.com/OctopusDeploy/Sashimi/blob/master/source/Server.Contracts/ActionHandlers/IActionHandler.cs). It is the interface between server and Calamari and is central to anything you that needs to be executed on or on behalf of a target. The main responsibility of an ActionHandler is to invoke the correct command in the correct flavour of Calamari.