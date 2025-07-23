Created a new screen called friend_screen.dart

Functions inside friend screen:
searchUserById() - logic for searching for another user based on the given UID from Firebase which will display the display name and the option to send the friend request.

sendFriendRequest() - makes documentation for the database based on the sender's and receiver's UID, timestamp, and a status which starts as pending. 

getFriendIdsStream() - this goes to the documentation on the database where it looks for friend request that got the status 'accepted' and displays to both users in the friends screen the list of friends.

getIncomingRequestsStream() - this is the logic for the pending friend requests that will be sent to the database and will show be used to show incoming friend requests on the UI.

Widget build() - a simple page that shows Friends as the title, your account ID you are able to send to another person for them to search for you, a searchbar where you can look for other users, search results will go under it, a list of incoming friend requests and a list of your friends with their display name and UID. And finally a slide button where you are able to give them permission to see your location. 

Update Firebase rules to allow searching for other users, location grabbing, and grabbing another user's location.

map_page.dart changes 
Functions inside map screen:

_showSharingFriends() - it makes a list of all your friends and are sharing their location with you. Then it puts the display name in a list which is accessed in the UI. Each name becomes its own button where on pressed, grabs that friend's lat and lng and brings the camera to that grabbed location as well as putting a magenta marker on that location that lasts for 5 seconds. 

