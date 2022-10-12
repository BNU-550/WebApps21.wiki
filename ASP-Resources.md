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

## Guide to using Blazor
### Tutorials for Blazor
[Microsoft Blazor with Data](https://docs.microsoft.com/en-gb/learn/modules/interact-with-data-blazor-web-apps/5-exercise-access-data-from-blazor-components)      
[Microsoft Blazor Documentation](https://docs.microsoft.com/en-us/dotnet/architecture/blazor-for-web-forms-developers/)    
[Blazor School Intro to Blazor Server](https://blazorschool.com/tutorial/blazor-server/dotnet6/introduction-278815)      
### Other Blazor Websites
[Blazor University](https://blazor-university.com/)     
[Learn Blazor](https://learn-blazor.com/index.htm)     
[Blazor School](https://blazorschool.com)      

Tran, Huy. Blazor Server .NET 6 Fundamentals (p. 1). Blazor School. Kindle Edition. )
### YouTube Videos for Blazor
I have found 3 sets of YouTube tutorials on how to use Blazor

[Beginners Guide to Blazor](https://www.youtube.com/watch?v=9BhbGbTsyeE&t=4s&ab_channel=dotNET)    
[Blazing-Pizza Tutorials](https://www.youtube.com/watch?v=gUfpfCluY34&ab_channel=VenkatMarisetty) 

[Building Flappy Bird with Blazor: Tutorial 1](https://www.youtube.com/watch?v=wTmZCu16LNU&ab_channel=ErinMcLaughlin)    
[Building Flappy Bird with Blazor: Tutorial 2](https://www.youtube.com/watch?v=QHBFd6TCFR4&ab_channel=ErinMcLaughlin)    
[Building Flappy Bird with Blazor: Tutorial ](https://www.youtube.com/watch?v=DfJ5HVrWhnM&ab_channel=ErinMcLaughlin)

[Modern Web Dev with Blazor and .NET Core 6.0](https://www.youtube.com/watch?v=lRYrhj9lwQk&ab_channel=SSWTV%7CVideosfordevelopers%2Cbydevelopers)

The following videos compare the main ways of developing mobile apps

[Choosing the best mobile app framework](https://www.youtube.com/watch?v=4m7msadL5iA&t=628s&ab_channel=MicrosoftforStartups)     
[Best mobile development language 2022](https://www.youtube.com/watch?v=QSRS0YrsEN0&ab_channel=AndrewHoffman)     
[WebAssembly / Blazor Are The Future Of Web Development...DONT MISS OUT!](https://www.youtube.com/watch?v=7MmREBoO07o&ab_channel=CoderFoundry)      

## Derek Blazor Videos
1. [Introduction to Blazor](https://youtu.be/j7QOrQgWBQE)    
2. [Blazor Components - Product List](https://youtu.be/kYOZLwxgwuQ)     
3. [Dependancy Injection - Shopping Cart](https://youtu.be/XEJvM7Gg-kI)
4. [Shopping Items](https://youtu.be/8SWJGoe_iqk)
5. [Shopping Cart](https://youtu.be/xV7JYw0NJC0)

## Working with Images
[Working with Images in an ASP.NET Web Pages (Razor) Site](https://docs.microsoft.com/en-us/aspnet/web-pages/overview/ui-layouts-and-themes/9-working-with-images)

## Authorisation with Roles
You need to register at least two kinds of user, a customer that cannot access CRUD pages, and a member of staff who can
     
![ASP Users](https://github.com/BNU-550/WebApps21/blob/main/images/ASPNetUsers.png)

Then add the role such as Staff or Admin      
 
![ASP Roles](https://github.com/BNU-550/WebApps21/blob/main/images/ASPNetRoles.png)   

Then add the linking table AspNetUerRoles linking the id of a user to the role id    

![ASP UserRoles](https://github.com/BNU-550/WebApps21/blob/main/images/AspNetUserRoles.png)

You need to modify startup.cs by AddRoleManager() and AddPolicy() as shown below

![Startup.cs](https://github.com/BNU-550/WebApps21/blob/main/images/AddStaffPolicy.png)

If you are using Razor Pages then you must add **[Authorize(Roles="Staff")]** to the C# class

If you are using MVC then add the same annotation to either the controller class or any controller
method

## Bootstrap 5.1
You will need to modify the layout page as in 5.1 it fails.    
[How to update Bootstrap from 4.3 to 5.1](https://www.youtube.com/watch?v=di-m_SH-S-w&ab_channel=Keepcoding)

## US University Courses
![USA Courses](https://github.com/BNU-550/WebApps21/blob/main/images/USA_Computing%20Courses.jpg)