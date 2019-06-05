**Strava**
* https://labs.strava.com  Homepage with examples
* https://developers.strava.com/playground : Swagger
* https://developers.strava.com/docs/reference : Endpoints documentation
* https://developers.strava.com/docs : How to use the api
* https://www.strava.com/settings/api : Api client management

**Social**
* https://twitter.com/Strava
* https://twitter.com/StravaEng  
* https://medium.com/strava-engineering
* https://strava.simplecast.com

**Technical Endpoints**
* Authorization URL: https://www.strava.com/api/v3/oauth/authorize
* Token URL: https://www.strava.com/api/v3/oauth/token
 
**Flow Example**

1) https://www.strava.com/oauth/authorize?client_id=16923&response_type=code&redirect_uri=http://strava.com&approval_prompt=force&scope=activity:read
2) POST https://www.strava.com/api/v3/oauth/token?type=authorization_code&code=2cabc976b844508e9ff2bc6cb7c44841ec086b73&redirect_uri=strava.com&client_id=16923&client_secret=XXX

Response  
```json
{
    "token_type": "Bearer",
    "expires_at": 1559724170,
    "expires_in": 21600,
    "refresh_token": "5467275c8378d8b2a16676976bc0573e4f5d6754",
    "access_token": "136918f9a8aec945717656b84efa9fc8d80d3805",
    "athlete": {
        "id": 12921472,
        "username": "rdesreumaux",
        "resource_state": 2,
        "firstname": "Remi",
        "lastname": "D",
        "city": "",
        "state": "",
        "country": "",
        "sex": "M",
        "premium": true,
        "summit": true,
        "created_at": "2016-01-13T01:58:32Z",
        "updated_at": "2019-05-31T12:15:24Z",
        "badge_type_id": 1,
        "profile_medium": "https://graph.facebook.com/10153853988633850/picture?height=256&width=256",
        "profile": "https://graph.facebook.com/10153853988633850/picture?height=256&width=256",
        "friend": null,
        "follower": null
    }
}
```

GET https://www.strava.com/api/v3/athlete/activities?per_page=200  With the bearer (200 is the maximum items per page)