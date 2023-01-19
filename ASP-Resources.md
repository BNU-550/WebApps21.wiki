# Useful Resources for ASP.NET Core 6
## Main Microsoft ASP.NET Tutorials
[ASP.NET Core 6.0 Razor Movies](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/razor-pages/?view=aspnetcore-6.0)    
[ASP.NET Core 6.0 MVC Movies](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/first-mvc-app/start-mvc?view=aspnetcore-6.0&tabs=visual-studio)    
[ASP.NET Core 6.0 Razor Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/intro?view=aspnetcore-6.0&tabs=visual-studio)    
[ASP.NET Core 6.0 MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/?view=aspnetcore-6.0)    

## ASP.NET versus PHP
[PHP versus ASP.NET (2020)](https://www.excellentwebworld.com/php-vs-asp-net/)     
[Why ASP.NET Core is the best choice to build enterprise web applications](https://hub.packtpub.com/why-asp-net-core-is-the-best-choice-to-build-enterprise-web-applications-interview/)    
[PHP Frameworks versus ASP.NET Core](https://www.linkedin.com/pulse/php-frameworks-vs-aspnet-core-fakhar-anwar)    
[PHP versus ASP.NET: How to choose the right one](https://www.pixelcrayons.com/blog/php-vs-asp-net-how-to-choose-the-right-one/)


## Image Upload
[Git Repository Razor Pages File Upload Example](https://github.com/BNU-550/UploadFiles)    

This can be adapted to work in MVC or Blazor.  The OnPost() method would be in the controller, and the ImageUploadService would be injected into the Controller or a Razor Component using dependancy injection.

[YouTube Video on which it is based](https://www.youtube.com/watch?v=hcoKLORWbjY&ab_channel=SameerSaini)

## To display an image
~~~c#
    @if (Model.filePath != String.Empty)
    {
        <div class="result"><img src="@Model.filePath" alt="image" /></div>
    }
~~~
Where Model.filePath contains something like "images/dog.png" and images is a folder in thr wwwroot folder.

## Authorisation with Roles
You need to register at least two kinds of user, a customer that cannot access CRUD pages, and a member of staff who can
     
![ASP Users](https://github.com/BNU-550/WebApps21/blob/main/images/ASPNetUsers.png)
~~~c#
builder.Services.AddDatabaseDeveloperPageExceptionFilter();

builder.Services.AddDefaultIdentity<IdentityUser>(options => options.SignIn.RequireConfirmedAccount = true)
    .AddDefaultTokenProviders()
    .AddRoles<IdentityRole>()
    .AddRoleManager<RoleManager<IdentityRole>>()
    .AddEntityFrameworkStores<ApplicationDbContext>();
~~~
Then add the role such as Staff or Admin      
 
![ASP Roles](https://github.com/BNU-550/WebApps21/blob/main/images/ASPNetRoles.png)   

Then add the linking table AspNetUerRoles linking the id of a user to the role id    

![ASP UserRoles](https://github.com/BNU-550/WebApps21/blob/main/images/AspNetUserRoles.png)

You need to modify startup.cs by AddRoleManager() and AddPolicy() as shown below

![Startup.cs](https://github.com/BNU-550/WebApps21/blob/main/images/AddStaffPolicy.png)

If you are using Razor Pages then you must add **[Authorize(Roles="Staff")]** to the C# class

If you are using MVC then add the same annotation to either the controller class or any controller
method

[Video on Authorisation in MVC](https://www.youtube.com/watch?v=qvsWwwq2ynE&t=2450s&ab_channel=DigitalTechJoint)

## Bootstrap 5.1
You will need to modify the layout page as in 5.1 it fails.    
[How to update Bootstrap from 4.3 to 5.1](https://www.youtube.com/watch?v=di-m_SH-S-w&ab_channel=Keepcoding)

## US University Courses
![USA Courses](https://github.com/BNU-550/WebApps21/blob/main/images/USA_Computing%20Courses.jpg)