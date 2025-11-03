
Integrate the VismaNETSalesOrder into your .NET project!

The VismaNETSalesOrder Client Library targets .NetStandard 2.0.

## Installation via NuGet

To install the client library via NuGet:

* Search for `Qwips.ClientSdk.VismaNETSalesOrder` in the NuGet Library, or
* Type `Install-Package Qwips.ClientSdk.VismaNETSalesOrder` into the Package Manager Console.

## Getting started

- Create a new project or solution.  
  e.g.
  ```
  dotnet new console -o petstore
  cd petstore
  ``` 
- Add the nuget dependencies, which we will need for the SDK generated code to work:  
  e.g.
  ```
  dotnet add package Qwips.ClientSdk.VismaNETSalesOrder
  ```
- And that's it! you're ready to go! So, lets grab some data:  
  ```
  var data = await client.Data.GetAsync();
  ```
