For reference, a spreadsheet that visualizes the database schema - https://docs.google.com/spreadsheets/d/1N-juxFDRTSKpJTh9AKDpAPvLnVs-zy_xi0IbKMKqLUo/edit#gid=1194940376

### TABLES

#### Implemented
* [Events](#events)
* [Signups](#signups)
* [Posts](#posts)
* Photos
* Reviews

#### Yet to be implemented

* Tags
* Tagged_items
* Reactions/Kudos


### <a name="events"></a>Events

The events table will hold an internal log of all user activity on a campaign. Every atomic event gets logged in this table.

| id           | northstar_id            | event_type        | submission_type     | created_at | updated_at |
|--------------|-------------------------|-------------------|---------------------|------------|------------| 
| primary key  | The users northstar_id  | The type of event | User or Admin Event | Timestamp  | Timestamp  |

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
