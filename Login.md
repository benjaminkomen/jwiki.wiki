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
        "token": "123456abcdefg",
        "cookieprefix": "wikicities"
    }
}```

## Attempt to login WITH a token
Another login attempt is necessary by posting to the same url, but additionally to the lgname and lgpassword another key-value pair is needed with lgtoken equal to the token you received in the previous step. This will yield an answer in the following format containing result = Succes and lgtoken = _actual_edit_token than the first one.
```javascript
{
    "login": {
        "result": "Success",
        "lguserid": 999999,
        "lgusername": "Your_Username",
        "lgtoken": "4823923939393",
        "cookieprefix": "wikicities",
        "sessionid": "48484848484"
    }
}```

Furthermore some cookies are returned in the result. You can now perform edits using intoken=edit and lgtoken=_actual_edit_token you received.