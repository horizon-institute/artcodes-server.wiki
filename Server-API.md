## OAuth

Most API calls require an [OAuth access token](https://developers.google.com/identity/protocols/OAuth2). Once obtained add the token to a call a
Authorizaton="Bearer <token>"

TODO How to get & use

## API Calls

### GET https://aestheticodes.appspot.com/recommended

### GET https://aestheticodes.appspot.com/experiences 

Returns a json object containing a list of experience ids. 

### GET https://aestheticodes.appspot.com/search

Returns a json object containing a list of experience ids. 

### GET https://aestheticodes.appspot.com/experience/_experience_id_?format=json

Returns a [json object](https://github.com/horizon-institute/artcodes-server/wiki/Experience-JSON) containing an experience.


### DELETE https://aestheticodes.appspot.com/experience/_experience_id_

Delete an experience. Need to be owner of the experience.

### PUT https://aestheticodes.appspot.com/experience/_experience_id_

Edit an experience. Need to be owner of the experience.

### POST https://aestheticodes.appspot.com/experience

Create a new experience

### POST https://aestheticodes.appspot.com/interaction 


