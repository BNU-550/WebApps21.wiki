# Filtering Products by Multiple Categories

This example is based of VideoGames each of which is available on multiple game platforms.  It is a many-to-many relationship between Game and Platform and the team wanted to display all the games on the XBox platform in one page, and all the Playstation games in
the same page by using a filter.

![ERD](https://github.com/BNU-550/WebApps21/blob/main/images/Games%20ERD.png)

To make things more difficult there was no linking table in the database context class containing VideoGameID and PlatformID as Microsoft generated that database table automatically.

This team wanted to display VideoGames in different pages, one for each of the platforms.  In order to avoid having 6 almost identical pages, we wanted to have the one page displaying vidoe games, and use a filter to select which games to display.

I started by added a new **asp-route-** helper tag to the main menu links, e.g. 
~~~c#
    <li class="nav-item">
        <a class="nav-link text-dark" asp-area="" 
            asp-page="/Index" asp-route-filter="PlayStation">PlayStation 
        </a>
    </li>
~~~
 
**asp-route-filter** is a made up name.  A parameter has been added to the Index page’s onGet called **filter**

~~~c#
        public async Task OnGetAsync(string filter)
        {
             if(!String.IsNullOrEmpty(filter))
            {
                ViewData["Platform"] = filter;
            }

            VideoGames = await _context.VideoGames
                .Include(g => g.Platforms)
                .ToListAsync();
        }

~~~
That parameter is passed into the Index.cshtml page via ViewData[“Platform”]
The query has been modified to include the list of Platforms for each VideoGame
 
~~~c#
@page
@using ASP_Razor_TeamEXPFarmers.Models
@model ASP_Razor_TeamEXPFarmers.Pages.IndexModel

@{
    ViewData["Title"] = "DigiGame Video Game Listing";
    int colNo = 0;

    string filter = (string)ViewData["Platform"];
}
<header class="jumbotron">
    <h1>DigiGame Video Game Listing</h1>
</header>

~~~

I had to enter the VideoGame Platforms into the database table manually as it was not included in the
Seeding (which it could have been)

![Database Table](https://github.com/BNU-550/WebApps21/blob/main/images/GamePlatformsTable.png) 

I have only added platforms for 3 VideoGames, you will need to add more.

It works, but I do not like having so much C# code in the cshtml Razor page.
It would have been better if it could be done by a LINQ query in the
cshtml.cs page

~~~c#
        @foreach (var item in Model.VideoGames) 
        {
            bool isAvailable = false;
            
            if(String.IsNullOrEmpty(filter))
            {
                isAvailable = true;
            }
            
            if(item.Platforms != null && !isAvailable)
            {
                foreach(Platform platform in item.Platforms)
                {
                    if(platform.PlatformID.StartsWith(filter))
                    {
                        isAvailable = true;
                    }
                }
            }

            if(isAvailable)
            {
                if (colNo > 0 && colNo % 3 == 0)
                {
                    @:</div><div class="row">
                }
        
                <div class="col-lg-4">
                    <div class="card" style="width: 18rem;">
                      <img src="/images/@item.CoverImage" class="card-img-top" 
                        height=350 width=200 alt="Game cover">
                      <div class="card-body">
                        <h5 class="card-title">@item.Title</h5>
                        <p class="card-text">@item.Description</p>
                        <a href="#" class="btn btn-primary">View Game</a>
                      </div>
                    </div>
                </div>

                colNo++;                
            }
        }
~~~
I could not work out how to do such in a LINQ query


