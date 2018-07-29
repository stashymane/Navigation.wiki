| Command | Aliases | Permission | Description |
| --- | --- | --- | --- |
| navigation | | navigation.admin | Plugin administration command. |
| navigate | nav | navigation | Navigates to waypoints. |
| track | navtrack, trackplayer | navigation.track | Tracks players' positions. |
| waypoint | wp, navwaypoint | navigation.edit | Edits navigation waypoints. |
| waypoints | wps, waypointlist | navigation.list | Lists waypoints the player has access to. |
| waypoints [all] | | navigation.list.all | List all waypoints registered on the server. |

# Passive permissions
| Permission | Description |
| --- | --- |
| navigation.navigate.[id] | Allows navigating to a waypoint that requires permission |
| navigation.navigate.* | Allows navigating to all waypoints |
| navigation.coordinates | Allows navigating to specific coordinates |
| navigation.chatcoords | Displays the player clickable coordinates if sent via chat |
| navigation.compass | UNIMPLEMENTED: Allows using a compass to start navigation |
| navigation.receivecompass | UNIMPLEMENTED: Allows the player to receive a compass if they do not have one when navigating. |
