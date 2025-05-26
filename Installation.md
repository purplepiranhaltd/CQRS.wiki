![Logo](https://raw.githubusercontent.com/purplepiranhaltd/cqrs/refs/heads/main/assets/package-icon.jpg)

The CQRS library is available as Nuget packages from <a href="https://www.nuget.org/packages?q=PurplePiranha.Cqrs" target="_blank">nuget.org</a>.

The are three packages:
```
PurplePiranha.Cqrs.Core
PurplePiranha.Cqrs.Validation
PurplePiranha.Cqrs.Permissions
```
## PurplePiranha.Cqrs.Core
This package is the base library and the only package that you need to install in order to implement CQRS in your project. This also installs PurplePiranha.FluentResults as these are used in the return from a command or query.

To register the required services with the DI container call the `AddCqrs()` extension method on your service collection.
```
services
   .AddCqrs();
```

## PurplePiranha.Cqrs.Validation
This package allows validation of the command or query inputs before the command is executed. It used the <a href="fluentvalidation.net" target="_blank">FluentValidation</a> library.

To register the required services with the DI container call the `WithCqrsValidationModule()` extension method on your service collection after calling `AddCqrs()`.
```
services
   .AddCqrs()
   .WithCqrsValidationModule();
```

## PurplePiranha.Cqrs.Permissions
This package allows the configuration of permissions for each command or query.

To register the required services with the DI container call the `WithCqrsPermissionsModule()` extension method on your service collection after calling `AddCqrs()`.
```
services
   .AddCqrs()
   .WithCqrsPermissionsModule();
```
By default when a command or query fails due to lack of permissions a `Result` object is returned with a failure type of `PurplePiranha.Cqrs.Permissions.Failures.NotAuthorisedFailure`. If you require a different failure type then this can be overridden when registering the services.
```
services
   .AddCqrs()
   .WithCqrsPermissionsModule(new CqrsPermissionsOptions() { 
                    NotAuthorisedFailureType = typeof(ApplicationNotAuthorisedFailure) 
                });
``` 

## Using the Validation and Permissions modules together
When registering the services, order is important. If permissions are registered first then, if the permission check fails, validation will not occur. Likewise if validation is registered first and fails, the permission check will not occur.

It is up to you to decide the best order of registration.