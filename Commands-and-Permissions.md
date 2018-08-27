| Command | Aliases | Permission | Description |
| --- | --- | --- | --- |
| navigation | | navigation.admin | Plugin administration command. |
| navigate | nav | navigation | Lists waypoints and navigates to them. |
| track | navtrack, trackplayer | navigation.track | Tracks players' positions. |
| waypoint | wp, navwaypoint | navigation.edit | Edits navigation waypoints. |

# Passive permissions
| Permission | Description |
| --- | --- |
| navigation.navigate.[id] | Allows navigating to a waypoint that requires permission |
| navigation.navigate.* | Allows navigating to all waypoints |
| navigation.coordinates | Allows navigating to specific coordinates |
| navigation.chatcoords | Displays the player clickable coordinates if sent via chat |
| navigation.compass | UNIMPLEMENTED: Allows using a compass to start navigation |
| navigation.receivecompass | Allows the player to receive a compass if they do not have one when navigating. |
| navigation.list.all | Allows listing all waypoints regardless of permission. |
