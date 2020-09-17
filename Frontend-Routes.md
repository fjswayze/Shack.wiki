# Frontend Routes
Shack's components have the following structure:
* `Root`
  * `App` 
     * (main component goes here)
 

The following Routes render components between `NavBar` and `Footer`:

* `/`
  * `Splash`
      * NavBar
      * Footer 
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `channel/:channelId`
   * `ChannelComponent`
      * `MessagesIndex`
         * `MessagesIndexItem`
      * `MessageForm` 
      * `MembersModal`
         * `MembersModalIndex`
         * `MembersModalSearch`
         * `MembersModalForm`
   * `AppNavBar`
   
   * `Sidebar` 
      * `NewMessageForm`
      * `ChannelForm` 
      * `ChannelsIndex`
      * `DirectMessagesIndex`
      * `DirectMessagesForm`
* `/direct_message/:direct_messageID`
   * `DirectMessageComponent`
      * `MessagesIndex`
         * `MessagesIndexItem`
      * `MessageForm` 
      * `MembersModal`
   * `Sidebar` 
      * (Same as the sidebar in `/users/:userId/channel/:channelId`)

 
