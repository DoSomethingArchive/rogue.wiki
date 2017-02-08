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
			"event_id" : 6,
			"northstar_id": "5550f8ec469c64bf3d8b6a63",
			"campaign_id": 1173,
			"campaign_run_id": 1324,
			"quantity": 300,
			"quantity_pending": null,
			"why_participated": "This campaign is very important to me",
			"created_at": "2017-01-09 20:10:54",
			"updated_at": "2017-01-09 20:10:54",
			"posts": {
				"data": [
					{
						"post_id": 3,
						"event_id": 19,
						"type": "photo",
						"content": {
							"media": {
								"url": "https://s3",
								"editited_url": "https://s3"
							},
							"caption": "This is the caption",
							"status": "pending",
                                                        "source": "phoenix-web",
							"created_at": "2017-01-21 20:10:54",
							"updated_at": "2017-01-21 20:10:54"
						}
					}
				]
			}
		}
	]
}
```

`GET /events` 
* Not needed at the moment but this endpoint would provide a way to get a log of the history of a resource over time. 

