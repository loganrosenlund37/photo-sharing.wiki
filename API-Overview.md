### Pictures
- Post
  - Sent: picture file, prompt_id
  - Returned: success or fail
- View
  - Sent: filters
  - Returned: All pictures filtered by filters
- Favorite
  - Sent: picture_id
  - Returned: success or fail
- Unfavorite
  - Sent: picture_id
  - Returned: success or fail

### Prompts
- Post
  - Sent: Name
  - Returned: success or fail
- View
  - Sent: filters (current week or not)
  - Returned: success or fail
- Vote
  - Sent: prompt_id
  - Returned: success or fail
- Unvote
  - Sent: prompt_id
  - Returned: success or fail

### Auth
- Login
  - Sent: username, password
  - Returned: token
- Verify
  - Sent: token
  - Returned: success or fail
- Logout
  - Sent: N/A
  - Returned: success or fail