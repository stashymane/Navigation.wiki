# Navigating & tracking
To navigate to a waypoint, simply type `/navigate <waypoint>`, and to navigate to specific coordinates, type `/navigate <x> (y) <z>`. The Y axis is optional - if omitted, the plugin will not count height into the distance between you and the destination.  
Don't know any waypoints? Type `/waypoints` to list all available options.  
To track a player, type `/track <player>`. The compass will now point to that player's location. To stop, type `/track`.

# Creating/editing waypoints
Want to create a new waypoint? Type `/waypoint new` and set all of the variables via `/waypoint set`. To check if the waypoint is ready, type `/waypoint review (id)` and if all variables are set correctly, type `/waypoint save` to save it.  
To change a waypoint type `/waypoint edit <id>` and set variables with `/waypoint set` as you please just like when creating a new one. Just don't forget to `/waypoint save`.  
Changed your mind? Type `/waypoint cancel` to stop editing your current waypoint. If you really dislike it you can delete it with `/waypoint delete <id>`.

Need to create waypoints fast? Use shorthand parameters along with the short alias `/wp`! Every variable (except for `id` since it's short already) has a short variant - just type their first letter to set them. Since `ignoreHeight` and `item` have the same first letter, `item` is `i` and `ignoreHeight` is `ih`.