When I started this project, I wasn't entirely sure what would be involved. Here's my documentation of the process as it unfolded:

> ### Actual Implementation Timeline (Updating As I Go)
> #### FRI 8/13
> - ✔ Code HTML sections: landing page, how-to, & game container
> - ✔ override ‘onscroll’ event in game container `sort of did this, then scrapped it`
> - ✔ Code networking/social media links
> 
> #### SAT 8/14
> - ✔ Code grid array `roadblock - spent several hours trying to figure out how to get my functions to return the results that I was logging to terminal but otherwise not receiving; the next morning I woke up and found the solution in 10 minutes: closure`
> 
> #### SUN 8/15
> - ✔ Get grid array into DOM
> - ✔ Code HTML/CSS for collected resources bar
> - ✔ Draw game icons (resources, ants, stats, quickview)
> - ✔ Code HTML/CSS for game icons
> - ✔ Create Coolony title graphic & put it on landing page
> - ✔ Draw clouds, put them onto landing page, add subtle animation
> 
> #### MON 8/16
> - ✔ Complete board factory (including all tile-related functions)
> - ✔ Put revised board into DOM
> 
> #### TUE 8/17
> - ✔ Code player class
> - ✔ Code ant class
> - ✔ Code ants list: enables player to assign tasks
> 
> #### WED 8/18
> - ✔ Fix / finish ants list modal
> - ✔ Code ant energy/appetite decay
> - ✔ Enable new tunnel excavation / tile discovery (including 'build mode')
> 
> #### THU 8/19
> - ✔ Deploy (GitHub Pages)
> - ✔ Create blinking text that shows the user how to start playing
> - ✔ Write how-to
> 
> ### Bonus Features (Future Goals)
> 1. ✔ Game tile graphics
> 1. Hover a tile to see a basic list of the ants on that tile (ID, progress)
> 1. Enable user to click the nursery to upgrade it or view larvae progress
> 1. Look to refactor/dry up any code that could use some cleaning (especially modals-related code)
> 1. Attempt to put little ant icons onto tiles
> 1. Add hover & click event (quick assign) to ant icons
> 1. Ant drag & drop
> 1. Animation of ants running between task sites (shortest-path algorithm)
> 1. Separate ‘quickview’ page that allows player to play a text-only version of the game, where they have a list of their available resources, resource deposits, ants, and tasks (later, this could be adapted to a mobile format)
> 1. Ability for user to log in & retrieve previous game data