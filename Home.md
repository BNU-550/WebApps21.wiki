# CO550 WebApps Wiki 2022-23!

This wiki contains some additional resources for CO550, including the LogBooks for one of the assessments.    
It also contains the list of teams for the team project.

[Online Teams Meetings December 2021](https://github.com/BNU-550/WebApps21/wiki/Online-Team-Meetings)      
[MS Teams URL for Thursday Lesson G4.02 9:00-12:00](https://teams.microsoft.com/l/meetup-join/19%3aMozfeIDcEXwwKT20Xe4xdyXKuZptzghB6sUdo3JDjU01%40thread.tacv2/1632924438573?context=%7b%22Tid%22%3a%228fca115b-60cd-4375-a972-ef2b948c0fa5%22%2c%22Oid%22%3a%2285b2ffab-7112-48e6-92de-d2da18eedfeb%22%7d)     
[MS Teams URL for Thursday Lesson G5.01 13:00-16:00](https://teams.microsoft.com/l/meetup-join/19%3aizoqjxKiukTuAkBR1dA68w00AYEThpvD37yDPvrIS6Y1%40thread.tacv2/1632924982931?context=%7b%22Tid%22%3a%228fca115b-60cd-4375-a972-ef2b948c0fa5%22%2c%22Oid%22%3a%2285b2ffab-7112-48e6-92de-d2da18eedfeb%22%7d)
## Assessment CW1 Project Design

1. [Teams List Thursday 9:00 to 12:00](https://github.com/BNU-550/WebApps21/wiki/09-Student-Teams)
2. [Teams List Thursday 13:00 to 16:00](https://github.com/BNU-550/WebApps21/wiki/13-Student-Teams)
3. [CW1 Marking Scheme](https://github.com/BNU-550/WebApps21/wiki/CW1-Marking)
3. [CW2 Marking Scheme](https://github.com/BNU-550/WebApps21/wiki/CW2-Marking)

## Assessment CW2a

1. [LogBook 1](https://github.com/BNU-550/WebApps21/wiki/LogBook-1)
2. [LogBook 2](https://github.com/BNU-550/WebApps21/wiki/LogBook-2)
3. [LogBook 3](https://github.com/BNU-550/WebApps21/wiki/LogBook-3)
4. [LogBook 4](https://github.com/BNU-550/WebApps21/wiki/LogBook-4)
5. [LogBook 5](https://github.com/BNU-550/WebApps21/wiki/LogBook-5)

## Displaying Products to Customers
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

