## Leagues

This document contains all routes and methods in relation to leagues.

### View all leagues

- Request Type: `HTTP GET`
- Endpoint: `/api/leagues`

<details>
<summary>View Response Example</summary>

```json
{
    "error": false,
    "message": "Successfully fetched leagues",
    "data": [
        {
            "id": "6b0a76ddaf42ae846e6ca40a",
            "title": "Another Example Run",
            "invite_code": "7LX4B8XM",
            "host": {
                "id": "6b067c9dd715b3700cb862c7",
                "display_name": "peter",
                "full_name": "Peter Soboyejo",
                "points_earned": 0,
                "date_created": "2026-11-25T06:13:49.948Z"
            },
            "start_date": "2026-11-28T06:34:27.000Z",
            "end_date": "2026-12-28T06:34:27.000Z",
            "date_created": "2026-11-28T06:38:21.437Z",
            "participant_count": 1,
            "progress": 50,
            "total_tasks": 4,
            "tasks_completed": 2
        }
    ]
}
```
</details>

### Create a League

- Request Type: `HTTP POST`
- Endpoint: `/api/leagues/create`
- Notes
    - The date fields (`start_date` and `end_date`) must be of the IS8601 standard.
    - The `title` field is required and cannot be an empty string
    - The `tasks` field must contain at least one task object
    - `task[n].points` must be >= 50 and be divisble by 50 (i-e: 50, 100, 150, etc)

> Request Example
```json
{
    "title": "Example League",
    "start_date": "2026-11-25T06:00:10Z",
    "end_date": "2026-12-25T06:00:10Z",
    "tasks": [{
            "title": "Go hit the skatepark",
            "description": "You don't need to do any crazy tricks just get out and do something even if its not a skatepark!",
            "points": 200,
            "accepts_image": false
        },
        {
            "title": "Do your own oil change",
            "description": "We know your putting miles on that car this summer",
            "points": 100,
            "accepts_image": true
        }
    ]
}
```

<details>
<summary>View Response Example</summary>

```json
{
    "error": false,
    "message": "League successfully created",
    "data": {
        "id": "6b10e9ccbfd0cac330c11289",
        "title": "Example League 2",
        "invite_code": "9GRV5UMC",
        "host": {
            "id": "6b067c9dd715b3700cb862c7",
            "display_name": "peter",
            "full_name": "Peter Soboyejo",
            "points_earned": 0,
            "date_created": "2026-11-25T06:13:49.948Z"
        },
        "start_date": "2026-11-25T06:00:10.000Z",
        "end_date": "2026-12-25T06:00:10.000Z",
        "date_created": "2026-12-03T04:02:20.679Z",
        "participant_count": 1,
        "progress": 0,
        "total_tasks": 2,
        "tasks_completed": 0
    }
}
```
</details>

### Get League by ID

- Request Type: `HTTP GET`
- Endpoint: `/api/leagues/:league_id`
- Notes
    - `:league_id` must be a valid league ID string

<details>
<summary>View Response Example</summary>

```json
{
    "error": false,
    "message": "League successfully fetched",
    "data": {
        "id": "6b067caed715b3700cb862c8",
        "title": "Example League",
        "invite_code": "H77WD6F9",
        "host": {
            "id": "6b067c9dd715b3700cb862c7",
            "display_name": "peter",
            "full_name": "Peter Soboyejo",
            "points_earned": 0,
            "date_created": "2026-11-25T06:13:49.948Z"
        },
        "start_date": "2026-11-25T06:00:10.000Z",
        "end_date": "2026-12-25T06:00:10.000Z",
        "date_created": "2026-11-25T06:14:06.855Z",
        "participant_count": 1,
        "progress": 50,
        "total_tasks": 2,
        "tasks_completed": 1
    }
}
```
</details>

### Get League Submissions

- Request Type: `HTTP GET`
- Endpoint: `/api/leagues/:league_id/submissions`
- URL Parameters:
    - `task`: Optional parameter. Filter results by a task ID to display only submissions pertaining to a task
- Notes
    - `:league_id` must be a valid league ID string

<details>
<summary>View Response Example</summary>

```json
{
    "error": false,
    "message": "Submissions successfully fetched",
    "data": [
        {
            "id": "6b0b5c5faf42ae846e6ca411",
            "summary": "Read Dracula by Bram Stoker",
            "image_url": null,
            "task": {
                "id": "6b0a76ddaf42ae846e6ca40f",
                "title": "Reading Goal",
                "points": 100,
                "description": "A Goodreads Link will suffice, book has to be at least 150 pages.",
                "accepts_image": false,
                "completed": true,
                "league_id": "6b0a76ddaf42ae846e6ca40a",
                "league_title": "Another Example Run"
            },
            "created_by": {
                "id": "6b067c9dd715b3700cb862c7",
                "display_name": "peter",
                "full_name": "Peter Soboyejo",
                "points_earned": 0,
                "date_created": "2026-11-25T06:13:49.948Z"
            },
            "date_created": "2026-11-28T22:57:35.774Z"
        }
    ]
}
```
</details>

### Get League Tasks

- Request Type: `HTTP GET`
- Endpoint: `/api/leagues/:league_id/tasks`
- Notes
    - `:league_id` must be a valid league ID string

<details>
<summary>View Response Example</summary>

```json
{
    "error": false,
    "message": "Successfully fetched tasks",
    "data": [
        {
            "id": "6b067caed715b3700cb862ca",
            "title": "Go hit the skatepark",
            "points": 200,
            "description": "You don't need to do any crazy tricks just get out and do something even if its not a skatepark!",
            "accepts_image": false,
            "completed": false,
            "league_id": "6b067caed715b3700cb862c8",
            "league_title": "Example League"
        },
        {
            "id": "6b067caed715b3700cb862cb",
            "title": "Do your own oil change",
            "points": 100,
            "description": "We know your putting miles on that car this summer",
            "accepts_image": true,
            "completed": true,
            "league_id": "6b067caed715b3700cb862c8",
            "league_title": "Example League"
        }
    ]
}
```
</details>

### Get League Task

- Request Type: `HTTP GET`
- Endpoint: `/api/leagues/:league_id/tasks/:task_id`
- Notes
    - `:league_id` must be a valid league ID string
    - `:task_id` must be a valid task ID string

<details>
<summary>View Response Example</summary>

```json
{
    "error": false,
    "message": "Task fetched",
    "data": {
        "id": "6b067caed715b3700cb862cb",
        "title": "Do your own oil change",
        "points": 100,
        "description": "We know your putting miles on that car this summer",
        "accepts_image": true,
        "completed": true,
        "league_id": "6b067caed715b3700cb862c8",
        "league_title": "Example League"
    }
}
```
</details>

### Fetch League Members

- Request Type: `HTTP GET`
- Endpoint: `/api/leagues/:league_id/members`
- Notes
    - `:league_id` must be a valid league ID string

<details>
<summary>View Response Example</summary>

```json
{
    "error": false,
    "message": "Successfully fetched members",
    "data": [
        {
            "points": 100,
            "tasks_completed": 1,
            "user": {
                "id": "6b067c9dd715b3700cb862c7",
                "display_name": "peter",
                "full_name": "Peter Soboyejo",
                "points_earned": 0,
                "date_created": "2026-11-25T06:13:49.948Z"
            }
        }
    ]
}
```
</details>

### Submit Proof

- Request Type: `HTTP POST`
- Endpoint: `/api/leagues/:league_id/submit`
- Notes
    - `:league_id` must be a valid league ID string
    - This request is a multi-part request, meaning it does not send a JSON payload like other requests.
- Form Data
    - `image`: File, required for image required submissions.
    - `summary`: String, required for text-only submissions. Optional for image required submissions.
    - `task_id`: String, required. Task ID.

<details>
<summary>View Response Example</summary>

```json
{
    "error": false,
    "message": "Submission successfully created",
    "data": {
        "id": "6b10ee87bfd0cac330c1128d",
        "summary": "Some random summary text",
        "image_url": "https://task-tracker-cdn.nyc3.digitaloceanspaces.com/leagues/6b0a76ddaf42ae846e6ca40a/submissions/f77a20ed-cebb-463d-b743-009e40086ec2-Ascension_album.jpg",
        "task": {
            "id": "6b0a76ddaf42ae846e6ca40c",
            "title": "Daily Run",
            "points": 150,
            "description": "Complete 2+ mile runs throughout a 7 day period. You can post proof via Strava or Apple Health app. Whatever works best for you!",
            "accepts_image": true,
            "completed": true,
            "league_id": "6b0a76ddaf42ae846e6ca40a",
            "league_title": "Another Example Run"
        },
        "created_by": {
            "id": "6b067c9dd715b3700cb862c7",
            "display_name": "peter",
            "full_name": "Peter Soboyejo",
            "points_earned": 0,
            "date_created": "2026-11-25T06:13:49.948Z"
        },
        "date_created": "2026-12-03T04:22:31.938Z"
    }
}
```
</details>