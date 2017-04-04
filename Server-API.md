## OAuth

Most API calls require an [OAuth access token](https://developers.google.com/identity/protocols/OAuth2). Once obtained add the token to the Authorization header as "Bearer _token_"

TODO How to get & use oauth token

## API Calls

### GET https://aestheticodes.appspot.com/recommended

Return a Authentication not required.

### GET https://aestheticodes.appspot.com/experiences 

Returns a json object containing a list of experience ids. 

```json
[
"http://aestheticodes.appspot.com/experience/c161004c-1161-4a79-a9bb-b537bf1909d4",
"http://aestheticodes.appspot.com/experience/93350b2c-29bb-49c9-9c13-af363f91a349"
]
```

### GET https://aestheticodes.appspot.com/search?q=test

Returns a json object containing a list of experience ids of experiences that match the search terms. Authentication not required.
* q - the search terms

```json
[
"http://aestheticodes.appspot.com/experience/c161004c-1161-4a79-a9bb-b537bf1909d4",
"http://aestheticodes.appspot.com/experience/93350b2c-29bb-49c9-9c13-af363f91a349"
]
```

### GET https://aestheticodes.appspot.com/experience/_experience_id_?format=json

Returns a [json object](https://github.com/horizon-institute/artcodes-server/wiki/Experience-JSON) containing an experience. Without format=json, will return a html page with links to install the apps.

### DELETE https://aestheticodes.appspot.com/experience/_experience id_

Delete an experience. Needs to be owner of the experience.

### PUT https://aestheticodes.appspot.com/experience/_experience id_

Edit an experience. Needs to be owner of the experience.

### POST https://aestheticodes.appspot.com/experience

Create a new experience

### POST https://aestheticodes.appspot.com/interaction 


