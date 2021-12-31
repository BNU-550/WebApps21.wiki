# Partial Razor Pages
Many of the CRUD Pages can be used for the public pages as well.  Using Partial pages is a way of avoiding code duplication. The partial page can be used in a CRUD page and a public page.  The example that follows is how to user a Person Details page both for CRUD pages and for a My Account public page.

## Add a Razor Page View
This Razor page has no code behind file.  Cut out the main display element and paste it in this page.

Add a @model DataType which specify what type of model the page needs

~~~java
@using ASP_Razor_ProjectName.Models
@model Person
~~~
Notice there is no @page as this is not a Razor Page, but a Razor View.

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