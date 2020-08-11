In all extensions and Sashimi modules we have followed a pattern of abstracting access to the database and the underlying data model.

If a module needs to access information from the database it can take a dependency on one of a number of stores, for example `IUserStore`, `IProjectStore`.

Sometimes modules can also contribute data types to the models that are stored in the database, examples are

- [Account Types](Account-Types)
- [Deployment Target Types](Deployment-Target-Types)
- [Feed Types](Feed-Types)

In all of these cases, the module can provide a class for storing the specifics it needs. This class is always used as a property, usually called Details, on the internal model data type. So as an example, the a Sashimi model provide a new account type named `Foo` and using the class `FooAccount`. This would be stored in a row in the Account table, with the AccountType column value set to `Foo` and the `Details` property in the JSON column containing the serialised version of the class.

To contribute a new type of data you will have to implement a Provider interface, e.g. `IAccountTypeProvider`, `IDeploymentTargetTypeProvider`. These interfaces will require you to provide all of the things necessary to make the type work in Octopus, like the type details for the Model like we discussed in the previous paragraph, but also things like the type for serialising through the API, whether there are service messages to allow dynamic infrastructure features with this type and a host of other things.