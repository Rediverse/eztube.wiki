# The-Wrapper

# Info
Because the package isn't yet published, you can't use npm i. Replace pname with the location you have the index.js in

To use our API, you need to obtain an API-Key at https://console.cloud.google.com/apis/dashboard and activate the youtube-data-API v3.

To create a knew client, you need to first install our package with `npm i <pname>`. Then you can obtain the client using `const {client} = require("pname")`.

To now create a new instance, you have to use `const API = client()` or `const API = client()`

To get the key, use can use `API.soufdaskjfiasdjhaskfdhjkasdhfjskdhfjskdhfjagshjdgajszhghdjkfhsukdhfeusfdjfsjkehakhdfksjhgfsuhfskhfksejuzfusdfhusegfahsgfsdjfthdkfjghlsifjhsuidfhfdkjgliksdjfoisdgfjklfjgjlikdjgilsjgslkdgjhdfuhgsiufhekiuhfslikdfhsejf` or `API.soufdaskjfiasdjhaskfdhjkasdhfjskdhfjskdhfjagshjdgajszhghdjkfhsukdhfeusfdjfsjkehakhdfksjhgfsuhfskhfksejuzfusdfhusegfahsgfsdjfthdkfjghlsifjhsuidfhfdkjgliksdjfoisdgfjklfjgjlikdjgilsjgslkdgjhdfuhgsiufhekiuhfslikdfhsejf()`. Setting it is as simple: `API.soufdaskjfiasdjhaskfdhjkasdhfjskdhfjskdhfjagshjdgajszhghdjkfhsukdhfeusfdjfsjkehakhdfksjhgfsuhfskhfksejuzfusdfhusegfahsgfsdjfthdkfjghlsifjhsuidfhfdkjgliksdjfoisdgfjklfjgjlikdjgilsjgslkdgjhdfuhgsiufhekiuhfslikdfhsejf="new key"` or `API.setToken("new key")`

To get the key, use `API.soufdaskjfiasdjhaskfdhjkasdhfjskdhfjskdhfjagshjdgajszhghdjkfhsukdhfeusfdjfsjkehakhdfksjhgfsuhfskhfksejuzfusdfhusegfahsgfsdjfthdkfjghlsifjhsuidfhfdkjgliksdjfoisdgfjklfjgjlikdjgilsjgslkdgjhdfuhgsiufhekiuhfslikdfhsejf` or `API.gkdssoufdaskjfiasdjhaskfdhjkasdhfjskdhfjskdhfjagshjdgajszhghdjkfhsukdhfeusfdjfsjkehakhdfksjhgfsuhfskhfksejuzfusdfhusegfahsgfsdjfthdkfjghlsifjhsuidfhfdkjgliksdjfoisdgfjklfjgjlikdjgilsjgslkdgjhdfuhgsiufhekiuhfslikdfhsejf()`

When you have everything set up, you can request the API with the functions.





# Functions
Little Sidenote: Every function is asynchronous and returns a Promise. Use .then or await to wait for the promise to resolve

everything in Brackets is optional

```js
API.getVideoInfos("<Video-ID>"[, <amount of results>])
```

```js
API.getVideoStatus("<Video-ID>"[, <amount of results>])
```

```js
API.getPlayerEmbed("<Video-ID>")
```

```js
API.getChannelDetails("<channel-id or name>", <did you use the name? then true. standard: false>[, <amount of results>])
```

```js
API.getChannelStatus("<channel-id or name>", <did you use the name? then true. standard: false>[, <amount of results>])
```

```js
API.getChannelLocalization("<channel-id or name>", <did you use the name? then true. standard: false>[, <amount of results>])
```


```js
API.getChannelStats("<channel-id or name>", <did you use the name? then true. standard: false>[, <amount of results>])
```

```js
API.getChannelBranding("<channel-id or name>", <did you use the name? then true. standard: false>[, <amount of results>])
```

```js
API.getChannelPage("channelID"[, "channel section ID"])
```

```js
API.getChannelPageContent("channelID"[, "channel section ID"])
```

```js
API.getCaptionInfos(videoID)
```

```js
API.search(filter, maxResults=1)
```

```js
API.getPlaylists(filter, maxResults=5)
```

```js
API.getPlaylistsContentDetails(filter, maxResults=5)
```

```js
API.getPlaylistsLocalizations(filter, maxResults=5)
```

```js
API.getPlaylistsPlayer(filter, maxResults=1)
```

```js
API.getPlaylistsStatus(filter, maxResults=1)
```

```js
API.getPlaylistsItems(filter, maxResults=5)
```

```js
API.getPlaylistsItemsStatus(filter, maxResults=5)
```

```js
API.getPlaylistsItemsContentDetails(filter, maxResults=5)
```

```js
API.getComments(filter, format, maxResults=20)
```

```js
API.getCommentsReplies(filter, format, maxResults=20)
```

# Utils
To obtain the utils, use `const {utils} = require("pname")`

utils contain:
The ArrayList class
xinspect to inspect objects
forEach to loop over objects or strings. It expects as first parameter the object or string and as second a function that can contain these parameters: Element (the current element), index (the index of the element in the object, starting at zero), and the object itself.
validateObject(obj, template) validate if the structure and value type is equivalent to the of the template. Values don't count

# The ArrayList
The ArrayList adds a few methods to the Array:

`append(element)` Appends an element to the list

`clear` clears the ArrayList

`add(array|arraylist)` adds a array or arraylist to the current one

`remove(element)` removes the element from the list

`removeAt(index)` removes the element at the specified index

`search(query)` returns a list of elements, that got searched. query is a function that can take up to 3 parameters: Element (the current element), index (the index of the element in the object, starting at zero), and the object itself. It should return if the element should be added to the returned list

`filter_(function)` copies the current list and replaces the elements with the one, the function returns. Upon that, the new list is returned. the function is a function that can take up to 3 parameters: Element (the current element), index (the index of the element in the object, starting at zero), and the object itself. It should return the element which comes at the current position.

`random(amount[standard=1])` adds the specified amount of random numbers to the current list.