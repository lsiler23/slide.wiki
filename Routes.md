_Frontend_
- root: '/'
  - also the path for the homepage, which contains links to `sign in` and `sign up`
- sign up: '/get-started'
- sign in: '/sign-in'
- windows: '/windows/:id'
  - same route for both channel and DM type windows
  - on sign in, default to the general channel window
  - create forms for both types are modals, so no additional routes necessary
    - on window creation, redirect to the window path with the new window's id as wildcard
  - for auth: if a user manually enters '/messages', will be redirected to the general channel

_Backend_
  - Users:
    - GET 'api/users' (index)
    - POST 'api/users' (create)
  - Session:
    - POST 'api/session' (create)
    - DELETE 'api/session' (destroy)
  - Chats:
    - GET 'api/chats' (index)
  - Windows:
    - GET 'api/windows' (index)
    - GET 'api/windows/:id' (show)
    - POST 'api/windows' (create)