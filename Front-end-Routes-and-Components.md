# Frontend Routes
Shack's components have the following structure:
* `Root`
  * `App` 
     * `NavBar`
     * (main component goes here)
     * `Footer` 

The following Routes render components between `NavBar` and `Footer`:

* `/`
  * `Splash`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `/users/:userId/channel/:channelId`
   * `ChannelComponent`
      * `MessagesIndex`
         * `MessagesIndexItem`
      * `MessageForm` 
      * `MembersModal`
         * `MembersModalIndex`
         * `MembersModalSearch`
         * `MembersModalForm`
   * `Sidebar` 
         * `NewMessageForm`
         * `ChannelForm` 
         * `ChannelsIndex`
         * `DirectMessagesIndex`
         * `DirectMessagesForm`
* `/users/:userId/direct_message/:direct_messageID`
   * `DirectMessageComponent`
      * `MessagesIndex`
         * `MessagesIndexItem`
      * `MessageForm` 
      * `MembersModal`
   * `Sidebar` 
         * (Same as the sidebar in `/users/:userId/channel/:channelId`)

 
