# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` 
    * returns info for the specified user. 
    * Info includes profile picture, display name, local time, status (optional), What I do (optional), Skype (optional), and phone number (optional)
* `PATCH /api/users/` 
    * edit profile
* `POST /api/users/` 
    * sign up 
* `DELETE /api/users/` 
    * delete profile 
 
### `messages`

### `channels`
* `GET /api/channels/:id/messages` 
    * returns the messages for the specified channel 
    * messages are displayed with a timestamp and their sender's name + profile picture 
* `GET /api/channels/:id/users` 
    * returns the users who belong to this channel  
    * Users are displayed with their name + profile picture 
* `POST /api/channels/:id/messages/` 
    * creates a message in the channel 
* `PATCH /api/channels/:id/messages/` 
    * edit a message in the channel
* `POST /api/channels/` 
    * creates a channel 
* `DELETE /api/channels/:id` 
    * deletes a channel 
* `PATCH /api/channels/:id/`  
    * edit a channel 


### `direct_messages` 
* `GET /api/direct_messages/` 
    * return the users direct messages
* `GET /api/direct_messages/:id/messages` 
    * returns the messages for the specified conversation 
    * messages are displayed with a timestamp and their sender's name + profile picture
* `GET /api/direct_messages/:id/users` 
    * returns the users who belong to this direct_message conversation  
    * Users are displayed with their name + profile picture 
* `POST /api/direct_messages/:id/messages/` 
    * create a message in a direct_message conversation 
* `PATCH /api/direct_messages/:id/messages/`
    * edit message 
* `POST /api/direct_messages/` 
    * create a direct_message conversation 
* `PATCH /api/direct_messages/:id/` 
    * edit a direct message conversation by adding participants 
