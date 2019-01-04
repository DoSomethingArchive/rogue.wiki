# Overview
In interest of transparency and making our team's work more accessible and digestible to the org, Team Bleed sends out a monthly update to staff (via email) summarizing the work we completed and why it is important to the org. In this email, we only include work done that is relevant to the org at large. Here, we'll post the monthly technical updates specific to the Rogue app. 

## December 2018
- Moved Faker to production deps & updated dependencies 
- You can now filter v3 /posts and /signups by source e.g. /api/v3/posts?filter[source]=sms
- Updated seeders with campaigns and removes Contentful ID functionality 
- Returns dates as a string instead of an object with hitting GET /api/v3/campaigns and GET /api/v3/campaign/:campaign_id endpoints 
- Updates viewAll method in PostPolicy to take into account clients with admin credentials. This fixed a bug where Gambit wasn’t receiving the full Post response because it didn’t allow the full response since there was no user.
- Also adds a SignupPolicy so the SignupTransformer also uses the Gate for permission logic.
- Configure New Relic extension in code and updated dependencies
- If there is no $signup (it has been soft deleted and we don't have cascading deletes yet) when hitting the /posts?include=signup, don't call SignupTransformer
- Fixed order of constraint/column deletion in old migration - fixed an issue running migrations in MariaDB that made it impossible to spin up a new Rogue database without a database dump made in MySQL.
- Updates /campaigns endpoint to be able to do /campaigns?filter[id]=800
  - Before, the v2 endpoint was /campaigns?ids=800 but changed it to be under filter to be more consistent with other endpoints.
  - Updated front end to grab from updated endpoint.

## October 2018
- Increases the rate limit to allow each IP to request 30 new images per minute (up from 15).
- Ran a load test on Rogue to understand thresholds when creating new signups and posts. Results [here](https://github.com/orgs/DoSomething/teams/team-bleed/discussions/29)! 

## September 2018
- Upgrades php to 7.2

## August 2018
- You can now set a custom `created_at` date when creating a post via the POST v3/post API endpoint. This was made so that Chompy could import specific dates for Historical FB Shares. 
- You can now filter by `created_at` via the v3 posts index.
- Force Delete Script created to hard delete posts that have `type` `share-social` and the `source` `importer-client` to delete the Facebook posts that were imported via :chompy:. (Context, we were seeing a lot of duplicates being made so we made the fix and want to start from the top. We decided to just hard delete all the ones that have been imported).

## July 2018
- The signups table in Rogue now has a `source_details` column.
- `share-social` is now an accepted post type. 
- All signup and post `source` values that are `NULL` are now updated to `phoenix-ashes`.
- All calls to NS API in unit tests are now mocked.
- `POST /v3/posts` endpoint now properly saving `why_participated` data on signup (bug!)
- When using the `&include=siblings` param on `GET /v3/posts`, it now limits to 5 siblings. This was because some posts had many siblings and this was causing the inbox to timeout since it was so slow! 
- When creating a post, you can now pass in a custom `created_at` date. This would be used in a case when we're importing data from the importer app (e.g. voter-reg posts, historical FB share posts, etc.).

## June 2018
- Rogue now uses SQS queues (previously used Redis) so we can run bigger jobs without hitting a memory limit. 
- The signups table in Rogue now has a `source_details` column.

## May 2018
- `GET /v3/posts` now only returns posts that are not tagged “Hide In Gallery” for non admins and non owners 
- Refactored how we handle request permissions by implementing Laravel's permission policies
- `remote_addr` in `posts` table in Rogue is removed and `0.0.0.0` is returned for all posts to not break anything 
- When we delete a post using the v3 endpoint, we also purge the key on Fastly. 


## April 2018
* Front end components are now updated to use v3 endpoints.
* Command to re-send posts and signups within a given date range (or all, if none given) to Quasar
  * Dates are based on the `updated_at` timestamps on the posts and signups
* [`v2/posts` quantity bug fixed!](https://github.com/DoSomething/rogue/pull/675) fixed!
* Updates `v3` endpoints for consistency 
  * Updates `v3/post/{post}/reactions` to `v3/posts/{post}/reactions`
  * Updates `v3/reviews` to `v3/posts/{post}/reviews`
* `v3/posts` Status Validation Update
  * Allows you to pass status when updating a post
  * Conditionally validates status based on post type
* Command to delete records created by Runscope and Ghost Inspector scheduled to run every hour at the 20th minute 
* `/v3/signups/:signup_id?include=posts` bug fixed 
  * Bug: when hitting the above endpoint, the first signup (and its posts) were always returned instead of the one identified by `:signup_id` in the endpoint (if you didn’t use `?include=posts`, then the endpoint worked fine). More details in the PR [here](https://github.com/DoSomething/rogue/pull/689).
* The “Good Photo” tag is now “Good Submission”
* New voter registration statuses are live in the Rogue database 
* Added `max_width=5000,max_height_4000` to photo validation 

## March 2018 
* Glide is shipped!
  * Unblocks the web team from editing images on the fly or adding member features to add filters or frames to their photos.
* Adds image throttling to prevent malicious behavior.
* "caption" changed to "text" on a post in the database since we’re not in the world of diverse action types.
* Script to review all posts under one signup.
* Work to return accepted quantity for Domino leaderboard, not total quantity (including pending and rejected)
* v2 endpoints now supports `type` and `actions` on a post. 
* The `activity` scope is required for any of the v3 endpoints in Rogue. The `write` scope is required for any create, update, delete v3 endpoints. 
* Re-structing and renaming of files in Rogue:
  * Now all v3 Controllers, Services (Managers), Repositories, Requests, Transformers, and Tests are at root level of directories. V2 and web files are moved under Legacy->Two or Legacy->Web
  * An additional Managers folder was created to hold formerly PostService and SignupService, now re-named to PostManager and SignupManager respectively. This was to differentiate between internal classes that dealt with business logic (now named Manager classes) and third-party services, like AWS.

## February 2018
* Messaging and Data 
  * Data is now pushed from Rogue to Quasar when an event happens in Rogue instead of regular ingestions which required Quasar to scrape data from Rogue via API
  * Quantity script has run to move quantity to live on post instead of signup
* Endpoints and user permissions
  * Improvements to data access by user type
    * Only admins and owners of signups will see `why_participated` and `source` from the Signup Transformer in v3 endpoints 
    *Only admins and owners of posts will see `tags`, `source`, and `remote_addr` from the Post Transformer in v3 endpoints  
  * Updated v3 endpoints to support new action columns when creating a post (type, action, and details)
* Database 
  * Added `source_details` to posts table and hardcodes campaign ID and run ID fallsbacks if it not provided in the referral code
* Feature enhancements, performance updates & security
  * Reportback Controller performance updates
  * Updates to Rogue to keep things secure after an accidentally leaked “password”
Enhancements to how we import voter registration into Rogue 

## January 2018
* Gateway PR OAuth error code fix that was causing issues between Rogue and Blink
* Ran script to change all sources that are `sms-mobilecommons` to `sms` in the signups and posts tables
* Updated Rogue to remove transaction ID incrementing logic (now lives in Gateway!)
* Added columns to the `posts` table for multiple action work 
* Purges images from the Fastly cache based on a cache key.
* Images are purged from cache when a post gets deleted or when it gets rotated.
* Added more unit tests to make sure we aren’t breaking Gambit when we deploy:
  * `/activity?filter[northstar_id]=123&filter[campaign_run_id]=456` test
  * test for submitting multiple posts to `/v2/posts`
  * test for submitting multiple posts to `/v3/posts`
* Ran script to move quantity from signups to posts in production
* Ran script to import images 
* Updates `POST /v3/posts` endpoint to allow you to submit a post without a quantity param or null as the quantity (both will be null in the database) 
* Adds columns to the posts table to store `type`, `action_bucket`, and `details`
* All v3 endpoints are updated with OAuth! 
  * `/reactions` now use OAuth so you don’t have to include `northstar_id` in request 
  * Updating a signup now uses OAuth
  * You can now use `?include=posts` query param on `GET /v3/signups`
  * When using `?include=posts` on `GET /v3/signups` and `GET /v3/signups/:signup_id`, authorization logic is as follows:
    * If the `?include=posts` query param is used, only show posts that are accepted for anonymous users.
    * If the user is an admin, they can see all posts!
    * If the signup belongs to the user, they can also see all posts (accepted, rejecting, pending).
* Work around how we get the Turbovote CSV into Rogue and allowing admins to do this! 
* Added Runscope tests for: 
  * `POST /v3/signups`
  * `GET /v3/signups/:signup_id`
  * `PATCH /v3/signups/:signup:id`
  * `GET /v3/signups`
  * `GET /v3/posts`
* Added /`v3/reviews` and `/v3/posts/:post_id/tag` endpoints 
* **Longshot**: created a whole bunch of model factories for lots of different scenarios (partially completed applications, fully completed applications, etc) and wrote an artisan command to generate test data. You can specify the exact type of data that you want and how much of it you want, or choose to create everything. For example, you can say “make me 3000 applications where the applicant has requested recommendations, but the recommenders have not filled them out yet” by running “php artisan 3000 submitted-app-recs”

## December 2017
* API endpoint updates 
  * We’ve started making updates to current API endpoints to move quantity from the signup to post objects. You can view more details and our progress [here](https://docs.google.com/spreadsheets/d/1t01ne-qmhgX0qZX2_WnawG3SG8qdP7sPEj4hOVtOy6k/edit#gid=2106872652)!
  * Updated v3 endpoints to use OAuth 2 instead of sending `northstar_id` in the request.
  * Updating all endpoints to account for quantity (v2 endpoints to store quantity on both signup and post and v3 endpoints to only store on the post)
* User flows and roadmap for voter registration. 
* Switched all of our environments to Heroku!
* Script to move quantity to posts run on Thor and data reviewed w/ James (will coordinate w/ other teams and run on Production when we return)
* Script to remove duplicate posts when we hit a Blink validation error and Blink re-tried to send. This has been run on Production.
* We now send `null` to Blink instead of `default` for posts that don’t have images or that have broken images. We also have started work on a script to store null instead of default in the database as well.
* Started creating more monitoring in Runscope for v3 endpoints.

## November 2017 
* Database updates
  * Missing signups script to put pre-Gambit signups into Rogue
  * Add quantity column to posts table 
  * Script to move quantity from signup to post 
* RESTful api endpoints 
  * POST /post/:post_id/reactions
  * GET /post/:post_id/reactions
* API endpoint updates 
  * We’ve started making updates to current API endpoints to move quantity from the signup to post objects. You can view more details and our progress here!
* Bugs
  * Stopped updating signup source when a new post is added
* JS linting and clean up
* Upgrade to Laravel 5.5! 
* Updating Wercker box w/ new dependencies
* Better docs and dev UX for NS tokens/Gateway
* Updated node & chromedriver in wercker box 
* Testing 
  * WithReviewing Jest test
  * User Search Flow Dusk test
  * Filtering Flow Dusk test

## October 2017
* New Relic Alerts & Pagination clean up
  * Quasar imports were causing many alerts. Improvements made to Rogue to quiet down New Relic Alerts  
  * Updated pagination to simple pagination on the activity endpoint (not the total aggregate number that's been causing performance issues) 
* Sending Signups directly to Rogue from P-N  
  * PN sending signups directly to rogue with an option to opt-out of affiliate messaging. 
* Jest test for Post
* RESTful endpoints progress
  * All v3 endpoints for /signups and /posts are created
    * GET /api/v3/signups
    * GET /api/v3/signups/:signup_id
    * DELETE /api/v3/signups/:signup_id
    * PATCH /api/v3/signups/:signup_id
    * GET /api/v3/posts
    * GET /api/v3/posts/:post_id
    * PATCH /api/v3/posts/:post_id
    * DELETE /api/v3/posts/:post_id
* Signupless reportback script 
  * Pulls in Pre-Gambit reportbacks that are living in Phoenix-Ashes. We missed these the first time around because they do not have signups. When we pull them into Rogue, we also make a signup for them so they will not be sad and lonely anymore.
* Missing signups script
  * These are Pre-Gambit signups that never made it to Phoenix-Ashes at all! We are going to pull them in to Rogue via a csv from James. We will be checking to see if the signup already exists to avoid creating any duplicates or mucking up the data.
* Event logic is updated
  * Now, when a post is updated, only a post event is created, not an additional signup event. Note: we'll refactor this more too though to use Laravel's event system.  


## September 2017
* Blink and Customer.io Integration - Blink and Customer.io are now notified when a user signs up for a campaign and when a user reports back. 