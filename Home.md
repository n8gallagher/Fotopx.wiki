**MVP**
## Post Pictures
    Allow a logged-in user to post a new photo. New photo information should persist to the database. Page should be adequately styled.
## Follows
    Allow a logged-in user to follow a photographer. should be added to the users following, should add self to the followed photographer's followers. the followed photographer should display on the logged-in user's following page.
## Home Feed
    Display's a logged-in user's home feed of photos. the page should be adequately styled.
## Profile Page
    A logged in user can see their own profile or the profiles of other photographers. Allows a user to upload a profile picture of themselves. displays correct information about the photographer or user. 
## Bonus: Tags
    A logged-in user can add tags to their own photos. Allows for adding and removing many tags. The page is adequately styled.
## Bonus: Discover
    A user can visit a discover page to find new content and creators. The page should be sorted by categories, styles and topics. The page should be adequately styled.
## Bonus: Notifications
    A user should be notified of new follows. A notification should be displayed in the header. The feature should be adequately styled.

**Schema**
## `users`
| `column name`  | `data type`  | `details`  |
|---|---|---|
| `id`  | integer  |  primary key | 
| `username`  |  string | not null, unique, indexed  |   
| `session_token`  | string  | not null, indexed, unique  |   
| `password_digest`  |  string | not null  |  

## `photos`
| `column name`  | `data type`  | `details`  |
|---|---|---|
| `id`  | integer  |  primary key | 
| `title`  |  string | not null, unique, indexed  |   
| `user_id`  | integer  | foreign key, not null  |   
| `description`  |  string | not null  |
| `img_url`  |  string | not null  | 

## `follows`
| `column name`  | `data type`  | `details`  |
|---|---|---|
| `id`  | integer  |  primary key | 
| `user_id`  | integer  | foreign key, not null  |   




**Sample State**
{
  "pokemon": {
    "id": 5,
    "name": "Rhydon",
    "attack": 130,
    "defense": 120,
    "moves": [
      "horn attack",
      // ...
    ],
    "poke_type": "ground",
    "image_url": "/assets/pokemon_snaps/112-054fbbe24b26953dc0a44be531802d9a5351e19386c5aad125e36e1d3006fd66.svg",
    "item_ids": [
      642,
      // ...
    ]
  },
  "items": {
    "640": {
      "id": 640,
      "name": "Small Concrete Wallet",
      "pokemon_id": 214,
      "price": 71,
      "happiness": 20,
      "image_url": "/assets/pokemon_potion.svg"
    },
    // ...
  }
}

