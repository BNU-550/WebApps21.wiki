# Filtering Products by Multiple Categories
Hi Jason

I have got the platform filtering working without duplicating the VideoGame display page.

Firstly I have added a new asp-route- helper tag to the menu links, e.g. 

 
Asp-route-filter is a made up name.  A parameter has been added to the Index page’s onGet called filter

 

That parameter is passed into the Index.cshtml page via ViewData[“Platform”]
The query has been modified to include the list of Platforms for each VideoGame
 
I had to enter the VideoGame Platforms into the database table manually as it was not included in the
Seeding (which it could have been)

 

I have only added platforms for 3 VideoGames, you will need to add more.

It works, but I do not like having so much C# code in the cshtml Razor page.
It would have been better if it could be done by a LINQ query in the
cshtml.cs page

I could not work out how to do such a query
