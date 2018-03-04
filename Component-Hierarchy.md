# General
 - Root 
   - App
     - NavBar
     - Main Page
     - Footer

# NavBar
 ## Home/Pre-Log In
  - Demo Button
  - Logo (redirects to root)

# Main Page
 ## Home
   - SessionButtonsContainer + SessionButtons
 ## Pre-Log In
   - SessionFormContainer + SessionForm
 ## Logged In
  ### Side Bar
   - GreetingContainer + Greeting
     - Includes Log Out button
   - Channels (text)
     - On click, triggers SearchChannels modal (see modals)
   - CreateChannelButton
     - Will trigger CreateChannel modal (see modals)
   - ChannelsIndexContainer + SideChannelsIndex
     - ChannelsIndexItem
      - Each channel title will route to that channel's view
   - Direct Messages (text)
   - CreateDMButton
     - Will trigger CreateDM modal (see modals)
   - DMIndexContainer + SideDMIndex
     - DMIndexItem
      - props: title(name(s))
  ### Window View
   - WindowContainer + Window
     - Render title, number of participants, topic (left)
     - Render date (center)
     - Render ChannelSearchContainer + MainChannelSearch(right)
     - ChatsIndexContainer + ChatsIndex
       - ChatsIndexItem
         - Render username, time created, content
     - CreateChatFormContainer + CreateChatForm
  ### Modals
   1. CreateDMFormContainer + CreateDMForm
      - SearchUsersFormContainer + SearchUsersForm
        - Updates props on UsersIndex, rerenders on change
      - UsersIndexContainer + UsersIndex
        - UsersIndexItemContainer + UsersIndexItem
          - props: image_url, username, real_name
   2. CreateChannelFormContainer + CreateChannelForm
      - Render WindowContainer + Window on submit
   3. SearchChannelsFormContainer + SearchChannelsForm
      - Updates props on ChannelsIndex, rerenders on change
      - ChannelsIndexContainer + ChannelsIndex
        - ChannelsIndexItemContainer + ChannelsIndexItem
          - props: title, timeCreated, numOfParticipants


  
   