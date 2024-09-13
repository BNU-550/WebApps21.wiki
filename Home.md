# CO550 WebApps Wiki 2022-23

This wiki contains some additional resources for CO550, including the LogBooks for one of the assessments.    
It also contains the list of teams for the team project.

## Microsoft ASP.NET 8.0 Tutorials

[Razor Pages Movies](https://learn.microsoft.com/en-gb/aspnet/core/tutorials/razor-pages/?view=aspnetcore-8.0)     
[MVC Movies](https://learn.microsoft.com/en-gb/aspnet/core/tutorials/first-mvc-app/start-mvc?view=aspnetcore-8.0&tabs=visual-studio)    
[Razor Pages Contoso](https://learn.microsoft.com/en-us/aspnet/core/data/ef-rp/intro?view=aspnetcore-8.0&tabs=visual-studio)    
[MVC Contoso](https://learn.microsoft.com/en-us/aspnet/core/data/ef-mvc/?view=aspnetcore-8.0)    

## Derek Blazor .NET 6.0 Videos
1. [Introduction to Blazor](https://youtu.be/j7QOrQgWBQE)    
2. [Blazor Components - Product List](https://youtu.be/kYOZLwxgwuQ)     
3. [Dependancy Injection - Shopping Cart](https://youtu.be/XEJvM7Gg-kI)
4. [Shopping Items](https://youtu.be/8SWJGoe_iqk)
5. [Shopping Cart](https://youtu.be/xV7JYw0NJC0)

## Assessment CW1 Project Design & CW2b Project Implementation

* [CW1 Marking Scheme](https://github.com/BNU-550/WebApps21/wiki/CW1-Marking)
* [CW2 Marking Scheme](https://github.com/BNU-550/WebApps21/wiki/CW2-Marking)

## Assessment CW2a ASP.NET Core 6.0 LogBooks

1. [LogBook 1](https://github.com/BNU-550/WebApps21/wiki/LogBook1)
2. [LogBook 2](https://github.com/BNU-550/WebApps21/wiki/LogBook2)
3. [LogBook 3](https://github.com/BNU-550/WebApps21/wiki/LogBook3)
4. [LogBook 4](https://github.com/BNU-550/WebApps21/wiki/LogBook4)
5. [LogBook 5](https://github.com/BNU-550/WebApps21/wiki/LogBook5)

## Displaying Products to Customers
This is an example of displaying multiple rows of Cards, 3 per row.  Each Card displays an image and some information.
~~~java
<header class="jumbotron">
    <h1>DigiGame Video Game Listing</h1>
</header>

<section>        
    <div class="row">
        @foreach (var item in Model.VideoGame) 
        {
            if (colNo > 0 && colNo % 3 == 0)
            {
                @:</div><div class="row">
            }
        
            <div class="col-lg-4">
                <div class="card" style="width: 18rem;">
                    <img src="..." class="card-img-top" alt="...">
                    <div class="card-body">
                        <h5 class="card-title">@item.Title</h5>
                        <p class="card-text">@item.Description</p>
                        <a href="#" class="btn btn-primary">View Game</a>
                    </div>
                </div>
            </div>
            colNo++;
        }
    </div>
</section>
~~~

