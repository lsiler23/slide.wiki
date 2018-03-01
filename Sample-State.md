```javascript
{
  entities: {
    chats: {
      1: {
        id: 1,
        body: 'first chat omg',
        author_id: 1,
        created_at: 2-28-17; 8:24PM,
        window: 1
      }
    },
    windows: {
      1: {
        id: 1,
        creator_id: 1,
        is_dm: false,
        is_public: true,
        title: 'first ever channel',
        participants: [1, 2, 3]
      },
      2: {
        id: 2,
        creator_id: 2,
        is_dm: true,
        is_public: false,
        title: nil,
        participants: [1, 2]
      }
    },
    users: {
      1: {
        id: 1,
        email_address: tester@gmail.com,
        username: imatest,
        real_name: Laurette Siler,
        icon_image: LINK
      },
      2: {
        id: 2,
        email_address: otterlyf@hotmail.com,
        username: helpmeout,
        real_name: nil,
        icon_image: nil
      },
      3: {
        id: 3,
        email_address: hotsauce101@yahoo.org,
        username: ilovehotsauce,
        real_name: Elon Musk,
        icon_image: LINK
      }
    }
  },
  errors: {
    session_errors: ['incorrect credentials', 'password too short']
  },
  ui: {
    dropdowns: ['logout', 'channel-search_all-channel', 'channel-search__sort-by'],
    modals: ['channel-search', 'create-channel', 'dm-search']
  },
  session: {
    
  }
}
```