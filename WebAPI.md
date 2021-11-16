# UNITracker web API

FULL URL: `http://DOMAIN/URL`

## URLS

* `/api/position/` 
    * Supported request methods: **GET**, **POST**
        * `GET`: Return all the stored positions
        * `POST`: Load a position of a user (*required parameters*: `user`, `latitude` and `longitude`)


* `/api/position/USER_ID/` 
    * Supported request methods: **GET**
        * `GET`: Return the last position of the user with `USER_ID` id.

* `/api/position/group/GROUP_ID/` (*NOT IMPLEMENTED YET*)
    * Supported request methods: **GET**
        * `GET`: Return the last position of all the users in the group `GROUP_ID`

* `/api/user/`
    * Supported request methods: **GET**, **POST**
        * `GET`: Return all the stored users
        * `POST`: Add a new user (*required parameters*: `user_id` - *optional parameters*: `name`)

* `/api/user/USER_ID/`
    * Supported request methods: **GET**
        * `GET`: Return details about the user with `USER_ID` id

* `/api/group/`
    * Supported request methods: **GET**, **POST**
        * `GET`: Return all the stored groups
        * `POST`: Add a new group (*required parameters*: `group_id` - *optional parameters*: `name`, `users (NOTE: list of user ids)`)

* `/api/group/GROUP_ID/`
    * Supported request methods: **GET**
        * `GET`: Return details about the group with `GROUP_ID` id

* `/api/group/GROUP_ID/members/`
    * Supported request methods: **GET**, **POST**
        * `GET`: Return all member of the group with `GROUP_ID` id
        * `POST`: Add new members to the group with `GROUP_ID` id(*required parameters*: `users (NOTE: list of user ids)`)
