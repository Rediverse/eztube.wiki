# The-Wrapper

To use our api, you need to obtain a API-Key at https://console.cloud.google.com/apis/dashboard and activate the youtube-data-api v3.

To create a knew client, you need to first install our package with `npm i <pname>`. Then you can obtain the client using `const {client} = require("pname")`.

To now create a new instance, you have to use `const API = client()` or `const API = client("your-api-key")`

To get the key, use can use `API.key` or `API.getToken()`. Setting it is as simple: `API.key="new key"` or `API.setToken("new key")`

When you have everything set up, you can request the API with the functions.