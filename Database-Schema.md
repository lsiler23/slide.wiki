SCHEMA 

- Chats:
  -  author_id, presence: true
  -  window_id, presence: true
  -  body, string, presence: true

- Windows (CREATOR_ID INDEXED):
  - creator_id, presence: true
  - isDM, boolean, presence: true
  - isPublic, boolean, presence: true 
      - for DMs, isPublic will be forced false
  - Title, string, presence: true 
      - for DMs, Title will be forced list of participant names

- Participations (join -- BOTH INDEXED):
  - participant_id, presence: true
  - window_id, presence: true

- Windowchats (join -- BOTH INDEXED):
  - chat_id, presence: true
  - window_id, presence: true

- Users (ID INDEXED):
  - email_address, presence: true, uniqueness: true
  - username, presence: true, uniqueness: true
  - real_name, optional
  - session_token, presence: true
  - password_digest, presence: true
  - icon_image, optional
      - will be provided a default if no photo

ASSOCIATIONS

- Chat Model:
  - belongs_to :author
  - belongs_to :window 

- User Model:
  - has_many :chats
  - has_many :created_windows
  - has_many :participations
  - has_many :windows,
    - through: :participations,
    - source: :window 
  
- Window Model:
  - belongs_to :creator
  - has_many: participations
  - has_many :participants,
    - through: :participations,
    - source: :participant
  - has_many :chats

- Participation Model: 
  - belongs_to :participant
  - belongs_to :window