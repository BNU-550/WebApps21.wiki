# Partial Razor Pages
Many of the CRUD Pages can be used for the public pages as well.  Using Partial pages is a way of avoiding code duplication. The partial page can be used in a CRUD page and a public page.  The example that follows is how to user a Person Details page both for CRUD pages and for a My Account public page.

## Add an empty Razor View
In Visual Studio Add New Item => Razor View - Empty, and name it something like _Person.  The underbar signifies a partial view.
This Razor view has no code behind file and no @page.  

Cut out the main display element of the CRUD page and paste it in this empty view.
Add a @model DataType which specifies what type of model the page uses in this case **Person**

~~~java
@using ASP_Razor_ProjectName.Models
@model Person
~~~

Anywhere the model is used needs changing from something like 
~~~java
        <dt class="col-sm-2">
            @Html.DisplayNameFor(model => model.Person.FirstName)
        </dt>
~~~
change to:-
~~~java
        <dt class="col-sm-2">
            @Html.DisplayNameFor(model => model.FirstName)
        </dt>
~~~
To use this partial View modify the CRUD page so it calls the partial View
~~~java
@model ASP_Razor_TeamEXPFarmers.Pages.Customers.DetailsModel

@{
    ViewData["Title"] = "Details";
}

<partial name="_Person" model="Model.Person" />

<div>
    <a asp-page="./Edit" asp-route-id="@Model.Person.PersonID" 
        class="btn btn-primary">Edit</a>
    <a asp-page="./Index" class="btn btn-success">Back to List</a>
</div>
~~~