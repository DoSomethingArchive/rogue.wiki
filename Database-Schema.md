For reference, a spreadsheet that visualizes the database schema - https://docs.google.com/spreadsheets/d/1N-juxFDRTSKpJTh9AKDpAPvLnVs-zy_xi0IbKMKqLUo/edit#gid=1194940376

### TABLES

#### Implemented
* [Events](#events)
* [Signups](#signups)
* [Posts](#posts)
* [Photos](#photos)
* [Reviews](#reviews)

#### Yet to be implemented

* Tags
* Tagged_items
* Reactions/Kudos


### <a name="events"></a>Events

The events table will hold an internal log of all user activity on a campaign. Every atomic event gets logged in this table.

| id           | northstar_id            | event_type        | submission_type     | quantity | quantity_pending | why_participated | caption | status | source | remote_addr | reason | created_at | updated_at |
|--------------|-----------|--------------|----------|---------|----------|-----------|------|------|------|------|-----------|-------------|----------|
| primary key  | The users northstar_id  | The type of event | User or Admin Event | The quantity submitted | quantity_pending changed or added | why_participated added or changed | The caption added or changed | the status added or changed| The remote address | The reason added or changed| Timestamp  | Timestamp  |

**Event Types**
* create_signup
* update_signup (TEMP)
* post_photo
* update_why
* update_quantity
* reaction
* review

#### Data Model
* Fillable fields - all fields except date fields
* Relationships 
  - `signup()` - an event has one signup
  - `post()` - an event has one post


### <a name="signups"></a>Signups

The events table will hold an internal log of all user activity on a campaign. Every atomic event gets logged in this table.

| id | event_id | northstar_id | campaign_id | campaign_run_id | quantity | quantity_pending | why_participated | created_at | updated_at |
|------|------|------|-------|-------|-------|-------|-------|-------|-------|
| primary key  | The id of the signup creation event   | The user's northstar id | the campaign node id | The campaign run node id | Overall approved quantity the user submits. | An unapproved quantity value. | Users submission for why they participated | Timestamp  | Timestamp  |

#### Data Model
* Fillable fields - all fields except date fields
* Relationships 
  - `event()` - a signup has one event.
  - `posts()` - a signup has many posts.


### <a name="posts"></a>Posts

The posts table allow us to use a [polymorphic relationship](https://laravel.com/docs/5.3/eloquent-relationships#polymorphic-relations) between a `Post` and a post sub-type like a `Photo` 

| event_id | signup_id | postable_id | postable_type | created_at | updated_at |
|----------|-----------|-------------|---------------|------------|------------|
|  The id of the signup creation event | The id the signup the post lives under | The id of the subtype record |  the subtype model | timestamp | timestamp |

#### Data Model
* Fillable fields
  - `event_id` 
  - `signup_id`
* Relationships 
  - `content()` - polymorphic relationship that gets the content of the post sub-type
  - `event()` - a post belongs to one event
  - `signup()` - a post belongs to one signup. 


### <a name="photos"></a>Photos

Holds all photo posts.

| id | northstar_id | file_url | edited_file_url | caption | status | source | remote_addr | created_at | updated_at |
|----------|-----------|-------------|---------------|------------|------------|---------|-----------|----------|----------|
|  primary key | the northstar id of the user the photo belongs to | the url of the original file on s3 | The url of the edited file on s3 | user submitted caption to go with the photo | the reviewed status | the soure of the post | the ip address of where the post was submitted from |  timestamp | timestamp |

#### Data Model
* Fillable fields
  - `event_id` 
  - `signup_id`
* Relationships 
  - `content()` - polymorphic relationship that gets the content of the post sub-type
  - `event()` - a post belongs to one event
  - `signup()` - a post belongs to one signup. 


### <a name="reviews"></a>Reviews

> This table is not very well thought through and is not fully implemented yet. 

Holds review log, comments left by admins

| event_id | signup_id | northstar_id | admin_northstar_id | status | old_status | comment | created_at | updated_at |
|----------|-----------|-------------|-------------|------------|------------|---------|-----------|----------|
| The event_id of the post being reviewed | the signup_id the post belongs to | the northstar_id of the user  | The northstar id of the admin | Revised status | the status value before the change | A comment left by the reviewer when reviewing.| Timestamp | Timestamp |

#### Data Model
* Fillable fields
  - `event_id` 
  - `signup_id`
* Relationships 
  - `content()` - polymorphic relationship that gets the content of the post sub-type
  - `event()` - a post belongs to one event
  - `signup()` - a post belongs to one signup. 