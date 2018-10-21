The login process is quite complicated. This is how it works (under the hood).

Note: use the following two headers in your requests:
User-Agent: jwiki on Windows 10 with JVM something
Content-Type: application/json

## Attempt to login without a token
What we have is a username and password. So the first thing we do is attempt to login with this username and password. To do this send a http POST request to: {host}/wiki/api.php?action=login&format=json with the lgname and lgpassword in the body as form-data.

This will return an object containing: result = NeedToken and token = the_actual_token. For example:
```javascript
{
    "login": {
        "result": "NeedToken",
        "token": "YOUR_TOKEN",
        "cookieprefix": "wikicities"
    }
}
```

## Attempt to login WITH a token
Another login attempt is necessary by posting to the same url, but additionally to the lgname and lgpassword another key-value pair is needed with lgtoken equal to the token you received in the previous step. This will yield an answer in the following format:
```javascript
{
    "login": {
        "result": "Success",
        "lguserid": YOUR_USERID,
        "lgusername": "YOUR_USERNAME",
        "lgtoken": "YOUR_LGTOKEN",
        "cookieprefix": "wikicities",
        "sessionid": "YOUR_SESSIONID"
    }
}
```

Furthermore some cookies are returned in the result.

## Getting the actual edittoken
You thought you were done? No, almost. A third step is required, to get the actual edittoken. Perform a GET request to the following url: {host}/api.php?prop=info&format=json&action=query&titles=Main%20Page&intoken=edit&lgtoken=YOUR_LGTOKEN It doesn't seem to matter which page title you use, the same edittoken is returned all the time. This is your result:
```javascript
{
    "query": {
        "pages": {
            "SOME_PAGE_ID": {
                "pageid": SOME_PAGE_ID,
                "ns": 0,
                "title": "Main Page",
                "touched": "2018-10-21T11:28:16Z",
                "lastrevid": 744208,
                "length": 13205,
                "starttimestamp": "2018-10-21T13:43:13Z",
                "edittoken": "YOUR_EDITTOKEN"
            }
        }
    }
}
```

You now have your edittoken, which will endit with a plus and two backslashes (+\\\\).