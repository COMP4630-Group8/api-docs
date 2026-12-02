## User

This document contains all routes and methods in relation to individual user endpoints.

### Fetch Feed

- Request Type: `HTTP GET`
- Endpoint: `/api/user/feed`

<details>
<summary>View Response Example</summary>

```json
{
    "error": false,
    "message": "Feed successfully fetched",
    "data": [
        {
            "id": "6b086c4b3e8ddb7e95f3c9a6",
            "summary": "",
            "image_url": "https://task-tracker-cdn.nyc3.digitaloceanspaces.com/leagues/6b067caed715b3700cb862c8/submissions/042bde83-0a33-47de-b31a-972782c6c70f-4fe6498f-ebd4-453e-89a8-888d02b16e93.jpg",
            "task": {
                "id": "6b067caed715b3700cb862cb",
                "title": "Do your own oil change",
                "points": 100,
                "description": "We know your putting miles on that car this summer",
                "accepts_image": true,
                "completed": true,
                "league_id": "6b067caed715b3700cb862c8",
                "league_title": "Example League"
            },
            "created_by": {
                "id": "6b067c9dd715b3700cb862c7",
                "display_name": "peter",
                "full_name": "Peter Soboyejo",
                "points_earned": 0,
                "date_created": "2026-11-25T06:13:49.948Z"
            },
            "date_created": "2026-11-26T17:28:43.999Z"
        }
    ]
}
```
</details>

### Fetch Agenda

- Request Type: `HTTP GET`
- Endpoint: `/api/user/agenda`

<details>
<summary>View Response Example</summary>

```json
{
    "error": false,
    "message": "Successfully fetched agenda",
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
        }
    ]
}
```
</details>