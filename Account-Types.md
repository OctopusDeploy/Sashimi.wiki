An account type defines a set of credentials that Octopus can use to authenticate against an external service.

To provide a new type of account you must implement the [IAccountTypeProvider](/blob/master/source/Server.Contracts/Accounts/IAccountTypeProvider.cs) interface. Server will store the data in the `Details` property of the Account objects in the Accounts table in the database.

It is not uncommon for the account providers to include a `Test` button in the portal UI, which means they also implement a [custom endpoint](Custom-Endpoints) for the test button to call.