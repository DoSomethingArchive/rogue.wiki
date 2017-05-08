For reference, a spreadsheet that visualizes the database schema - https://docs.google.com/spreadsheets/d/1N-juxFDRTSKpJTh9AKDpAPvLnVs-zy_xi0IbKMKqLUo/edit#gid=1194940376

### TABLES

#### Implemented
* [Events](#events)
* [Signups](#signups)
* [Posts](#posts) 
* [Reviews](#reviews)
* [Reactions/Kudos] (#reactions)

#### Yet to be implemented

* Tags
* Tagged_items

### <a name="events"></a>Events

The events table will hold an internal log of all user activity on a campaign. Every atomic event gets logged in this table. Events get created by when and "eventable" model (a model that we track events for) gets saved. 


| id           | eventable_id            | eventable_type | content
|--------------|-------------------------|----------------|-----------------|
| primary key  | The id of the thing that made the event | The type of thing that made the event| A json object describing the content that was inserted into the table.| 

#### Data Model
* Fillable fields - all fields except date fields
* Relationships 
  - `eventable()` - Events have a polymorphic relationship with posts, signups, reviews, and reactions.


### <a name="signups"></a>Signups

The signups table is the top-level container for all user activity. It holds a users signup record and that relates to all the posts under it.

| id | northstar_id | campaign_id | campaign_run_id | quantity | quantity_pending | why_participated | source | created_at | updated_at |
|------|------|------|-------|-------|-------|-------|-------|-------|-------|
| primary key  | The user's northstar id | the campaign node id | The campaign run node id | Overall approved quantity the user submits. | An unapproved quantity value. | Users submission for why they participated | The signup source | Timestamp  | Timestamp  |

#### Data Model
* Fillable fields - all fields except date fields
* Relationships 
  - `events()` - A signup has many events.
  - `posts()` - A signup has many posts.


### <a name="posts"></a>Posts

The posts table holds all the posts under a signup. 

| id | signup_id | northstar_id | url | caption | status | source | remote_addr | created_at | updated_at |
| -- | --------- | ------------ | --- | ------- | ------ | ------ | ----------- | ---------- | ---------- |
| Primary Key | The signup id that this post belongs to | The northstar id of the user who owns the post | A url to the content (i.e file url for photos) | The content caption | The review status | The submission source | The Remote address of the submission | Timestamp | Timestamp |

#### Data Model
* Fillable fields - all fields
* Relationships 
  - `events()` - A post has many events.
  - `signup()` - a post belongs to one signup. 
  - `review()` - A post has one review.

### <a name="reviews"></a>Reviews

Holds review log, comments left by admins

| id | signup_id | northstar_id | admin_northstar_id | status | old_status | comment | created_at | updated_at | post_id |
|----------|-----------|-------------|-------------|------------|------------|---------|-----------|----------|
| Primary Key | the signup_id the post belongs to | the northstar_id of the user  | The northstar id of the admin | Revised status | the status value before the change | A comment left by the reviewer when reviewing.| Timestamp | Timestamp | The post_id the review belongs to |

#### Data Model
* Fillable fields
  - `signup_id`
  - `northstar_id`
  - `admin_northstar_id`
  - `status`
  - `old_status`
  - `comment`
  - `post_id`
* Relationships 
  - `events()` - each review has events.
  - `post()` - each review belongs to a post.

### <a name="posts"></a>Reactions/Kudos

The reactions table holds all the reactions a post has.

| id | northstar_id | post_id | created_at | updated_at | deleted_at 
| -- | --------- | ------------ | --- | ------- | ------ | ------ | ----------- | ---------- | ---------- |
| Primary Key | The northstar_id of the user who owns the post | The post_id of the post that reaction belongs to | Timestamp | Timestamp | Timestamp of when (if) the post was "unliked" |

#### Data Model
* Fillable fields
  - `northstar_id`
  -  `post_id`
* Relationships 
  - `events()` - A reaction has many events.
  - `post()` - A reaction belongs to a post.  
  - `review()` - A post has one review.

### <a name="reviews"></a>Reviews

Holds review log, comments left by admins

| signup_id | northstar_id | admin_northstar_id | status | old_status | comment | created_at | updated_at | post_id |
|----------|-----------|-------------|-------------|------------|------------|---------|-----------|----------|
| the signup_id the post belongs to | the northstar_id of the user  | The northstar id of the admin | Revised status | the status value before the change | A comment left by the reviewer when reviewing.| Timestamp | Timestamp | The post_id the review belongs to |

#### Data Model
* Fillable fields
  - `signup_id`
  - `northstar_id`
  - `admin_northstar_id`
  - `status`
  - `old_status`
  - `comment`
  - `post_id`
* Relationships 
  - `events()` - each review has events.
  - `post()` - each review belongs to a post.