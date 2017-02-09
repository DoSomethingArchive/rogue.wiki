For full documentation, refer to the [Rogue documentation file](https://github.com/DoSomething/rogue/tree/master/documentation). 

## Endpoints

| Endpoint | Functionality |
| -------- | ------------- |
| POST /posts | Send a post to Rogue and/or update an existing signup |
| PUT /reviews | Update a post's (or multiple posts') status when an admin reviews the post(s) | 
| POST /signups | Send a signup to Rogue|

## Endpoint Outline

### `POST /posts`
* Used for sending new posts to Rogue
* Used for updating posts and/or signups in Rogue

#### Required parameters 
- northstar_id
- campaign_id
- campaign_run_id 

### `PUT /reviews` 
* Used for updating a post's (or multiple posts') status when an admin reviews the post(s)

#### Required parameters
- rogue_event_id
- status 

### `POST /signups`
* Used for sending new signups to Rogue
* Used for sending signup updates (i.e, quantity, why participated)

### `POST /reaction`

* Used to send reactions to Rogue

### `GET /activity`

* Get all activity, with filtering

**Proposed Query Parameters**
* **users** (string|csv) optional
  -  separated list of northstar ids of users to filter activity
* **campaigns** (string|csv) optional
  - Comma separated list of campagin ids to retrieve activity for
* **campaign_runs** (string|csv) optional 
  - Comma separated list of campaign runs to retrieve activity for
* **count** (integer) optional
  - The number of records to retrieve.
* **page** (integer) optional
  - Specify which page to return when using pagination
* **post_types** (string|csv) optional 
  - Specify if you only want activity of a certain post type i.e photos, videos, text 
  - Not needed until we have multiple types in the system
* **tags** (string|csv) optional 
  - Specify if you only want activity of a certain tag i.e good photo, good for sponsor.
  - Not needed until we have multiple types in the system

**Proposed Response**

```json
{
  "data": [
    {
      "signup_id" : 4,
      "signup_event_id" : 6,
      "submission_type" : "user",
      "northstar_id": "5550f8ec469c64bf3d8b6a63",
      "campaign_id": 1173,
      "campaign_run_id": 1324,
      "quantity": 300,
      "quantity_pending": null,
      "why_participated": "This campaign is very important to me",
      "signup_source" : "phoenix-web",
      "created_at": "2017-01-09 20:10:54",
      "updated_at": "2017-01-09 20:10:54",
      "posts": {
        "data": [
          {
            "post_id": 3,
            "post_event_id": 19,
            "submission_type": "user",
            "type": "photo",
            "content": {
              "media": {
                "url": "https://s3",
                "editited_url": "https://s3"
              },
              "caption": "This is the caption",
              "status": "pending",
              "remote_addr": "23.235.46.21",
              "post_source": "phoenix-web",                                               
              "created_at": "2017-01-21 20:10:54",
              "updated_at": "2017-01-21 20:10:54"
            }
          }
        ]
      }
      "events": {
        "data" : [
          {
            "event_id" : 4, 
            "event_type" : "signup",
            "submission_type" : "user",
            "quanity": null,
            "quanity_pending": 20,
            "why_participated": "This campaign is very important to me",
            "caption": null,
            "status" : null,
            "source" : "phoenix-web",
            "remote_addr" : null,
            "reason" (or "comment" as it is called in the reviews table) : null,
            "created_at": "2017-01-09 20:10:54",
            "updated_at": "2017-01-09 20:10:54",
          },
          {
            "event_id" : 19, 
            "event_type" : "post_photo",
            "submission_type" : "user",
            "quantity": null,
            "quantity_pending": null,
            "why_participated": null,
            "caption": "This is the caption",
            "status": "pending",
            "source" : "phoenix-web",
            "remote_addr": "23.235.46.21",
            "reason" (or "comment" as it is called in the reviews table) : null,
            "created_at": "2017-01-10 21:10:54",
            "updated_at": "2017-01-10 21:10:54",
          },
          {
            "event_id" : 19, 
            "event_type" : "update_signup",
            "submission_type" : "user",
            "quantity": 20,
            "quantity_pending": 20,
            "why_participated": "This campaign is very important to me",
            "caption": null,
            "status": null,
            "source" : "phoenix-web",
            "remote_addr": null,
            "reason" (or "comment" as it is called in the reviews table) : null,
            "created_at": "2017-01-11 12:10:54",
            "updated_at": "2017-01-11 12:10:54",
          },
        ]
      }
    }
  ]
}
```

`GET /events` 
* Not needed at the moment but this endpoint would provide a way to get a log of the history of a resource over time. 

