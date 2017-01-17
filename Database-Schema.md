For reference, a spreadsheet that visualizes the database schema - https://docs.google.com/spreadsheets/d/1N-juxFDRTSKpJTh9AKDpAPvLnVs-zy_xi0IbKMKqLUo/edit#gid=1194940376

### TABLES

#### Implemented
* [Events](#events)
* Signups
* Posts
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
  - has one signup
  - has one post



### <a name="signups"></a>Signups

The events table will hold an internal log of all user activity on a campaign. Every atomic event gets logged in this table.

| id | event_id | northstar_id | campaign_id | campaign_run_id | quantity | quantity_pending | why_participated | created_at | updated_at |
|------|------|------|-------|-------|-------|-------|-------|-------|-------|
| primary key  | The id of the signup creation event   | The user's northstar id | the campaign node id | The campaign run node id | Overall approved quantity the user submits. | An unapproved quantity value. | Users submission for why they participated | Timestamp  | Timestamp  |

#### Data Model
* Fillable fields - all fields except date fields
* Relationships 
  - belongs to one event
  - has many posts



