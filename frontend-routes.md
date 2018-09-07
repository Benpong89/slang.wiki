* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer
The following routes, defined in App, will render components between NavBar and Footer.

* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /users/:userId
  * ProfileComponent
  * ChannelComponent
  * DirectMessageComponent
* /channels/new
  * ChannelForm
* /channels/:channelId
  * ChannelShow
  * MessageForm
* /directmessages/:directMessagesId
  * DirectMessageForm
  * MessageForm