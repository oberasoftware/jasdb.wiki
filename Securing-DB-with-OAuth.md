JasDB can be secured using OAuth 2.0 protocol. In order to be able secure JasDB please following the procedure on [[JasDB User Security]]

## User OAuth in JasDB ##
When you secure JasDB with OAuth a new token endpoint will become active in your JasDB installation. This token endpoint will allow users to authenticate in JasDB and create a *oauth_token* that can be used to retrieve data from JasDB REST service.

*For administrating users and rights please look at the page [[JasDB User Security]]*

### Obtaining OAuth token ###
In order to retrieve a token the following POST operation to the following URL should be done:
```
POST https://localhost:7051/token?client_id=admin&client_secret=1234
```

This will retrieve a JSON fragment containing the oauth token:
```
{
grant: "valid"
access_token: "103106ad-c461-4c17-bd20-e2b2d9cce737"
sessionid: "779aba37-2650-4a6c-8ba4-158c955650c8"
token_type: "jasdb"
expires_in: 3600
}
```

### Gaining access ###
In order to gain access to the webservice the retrieved token and session identifier need to be passed on each request to the webservice. 
```
GET https://localhost:7051/Instances?oauth_token=103106ad-c461-4c17-bd20-e2b2d9cce737&sessionid=779aba37-2650-4a6c-8ba4-158c955650c8
```

It is also possible to pass the token and sessionid in the request headers to the webservice using the following headers ```oauth_token``` and ```sessionid```