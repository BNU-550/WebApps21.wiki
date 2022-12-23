# Blazor Server CRUD Videos
The videos below use the database first approach which is interesting, but it will work the same with code first approach.
The code first approach in Blazor is identical in Razor Pages and MVC.

[Blazor Server CRUD with Web API (Database First Approach)](https://www.youtube.com/watch?v=lDLT4jBM3gY&ab_channel=CodingJackpot)     
[Blazor Server CRUD without Web API (Database First Approach)](https://www.youtube.com/watch?v=gHL962D9JQQ&ab_channel=CodingJackpot)     
[Blazor Cascading DropDown Lists](https://www.youtube.com/watch?v=hJgjN_nJlrc&ab_channel=CodingJackpot)     

# Blazor CRUD Components
Blazor has no scaffolding for creating the CRUD pages, so this is a guide how to create suitable Blazor Components to fulfill these functions

[The Blazor Source Code is found here!](https://github.com/sambaker149/BlazorShoes/tree/shoes)
## Adding a DbInitialiser
This is the same as MVC and Razor pages.  To call the DbInitialiser add the following code just before app.Run()
```c#
// Initialize the database

var scopeFactory = app.Services.GetRequiredService<IServiceScopeFactory>();

using (var scope = scopeFactory.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();

    db.Database.EnsureCreated();
    SeedData.Initialise(db);
}

app.Run();
```

## Step 1 Create a Web Service or API Controller
[Creating a Web Service](https://github.com/BNU-550/WebApps21/wiki/AddressService)       
[Creating a Web API Controller](https://github.com/BNU-550/WebApps21/wiki/Web-API-Controller)

## Step 2 Create AddressesTable Razor Component
This component does the same job as the CRUD Index method which just lists the Addresses as a table.

[Creating an Addresses Index](https://github.com/BNU-550/WebApps21/wiki/BlazorAddressTable)

## Step 3 AddressTable Final Version
This component has all the functionality for CRUD, all in the single page.  This would not work well if there are too many attributes in the model as you can only display a limited number of tbale columns across the screen.  Also there is no data validation when editing a table row.  This functionality might work used by staff, but is not sufficient when used by Customers.  Customers would need full data validation.

This can be achieved by creating a separate Upsert Razor Component (Create/Update page)

[Addresses Table Version 2](https://github.com/BNU-550/WebApps21/wiki/BlazorAddressTable2)

## Step 4 Create UpsertAddress Razor Component
The edit and create Address operations are very similar and can be combined into one Razor Component called <UpsertAddress>

[Creating Upsert Address]()