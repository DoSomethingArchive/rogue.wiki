# Welcome to the Rogue wiki! 

### Overview

Rogue is DoSomething.org’s user activity service. It is as an admin application that allows the DoSomething.org staff to review, manage, and organize user activity that is tied to impact. It also provides an API for user activity as collected in the system. More details about our team can be found [here](https://docs.google.com/document/d/1FzK2rlX_WtHDxGCoM256qxly6w3dewBicb2KbntNhM4/edit#).

Please refer to the [Rogue Documentation](https://github.com/DoSomething/rogue/wiki/Rogue-Documentation) section of this wiki for any relevant documents. You can also follow along on any of our team discussions [here](https://github.com/orgs/DoSomething/teams/team-bleed).

#### Terminology 
Last Updated: 7/24/17

* **Signup**

A sign-up is the container for all user activity on a campaign. Thus, `quantity` and `why_participated` live on the signup. 

* **Posts**

Atomic pieces of content that a user could submit throughout their engagement with the campaign. A signup owns multiple posts. 

* **Status**

Reviewed status of a post. Possible statuses:
- `pending`: The post has not yet been reviewed. When a post first gets submitted to rogue, it gets a pending status.
- `accepted`: The post has been reviewed by and admin and accepted. 
- `rejected`: The post has been reviewed by and admin and rejected. 

* **Events**

Events are logged when items are created, updated, get reactions, when signups get created, etc etc. Events track everything that happens throughout the system.

Rogue timestamps are stored & returned in UTC time, which is 4 hours ahead of EST. (i.e., `created_at`,`updated_at')

* **Tags**

Posts can be "tagged" for better categorization in the system. Using tags we will be able to sort posts by tags like "good photo", "good for sponsor", etc. There is no defined set of tags at the moment. The tagging system built using [Laravel-Tagging](https://github.com/rtconner/laravel-tagging). 

#### Phoenix Terminology -> Rogue Terms

* Reportbacks - We can determine if a user has reported back or not by seeing if they have at least one post under their signup. Posts more directly correlate with what `reportback_items` were in Phoenix-ashes. So, the first post proves they reportedback, subsequent posts are just more reportback items. 

#### Stack 

* Frontend: React
* Backend Framework: Laravel
* Database: MySQL

### Contents

| Section |  Description |
|---------|--------------|
| [Database Schema](https://github.com/DoSomething/rogue/wiki/Database-Schema) | Overview of database tables and columns. |
| [API](https://github.com/DoSomething/rogue/tree/master/documentation)  |  API documentation
| [Admin Interface](https://github.com/DoSomething/rogue/wiki/Admin-Interface) | Admin interface Mocks, Routes, Explanations  |
| [Outstanding Questions](https://github.com/DoSomething/rogue/wiki/Outstanding-Questions) |