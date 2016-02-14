The API is located at /api/[path]. The valid paths are documented here.

## /api/show/

Displays a collection of shows

Options: type (all, active, archived), limit, page/skip/offset

The default limit is 50, and maximum limit is 200.

Example `GET /api/show/?type=all&limit=2`
```json
[
  {
    "name": "Garasjen",
    "showID": 6969,
  },
  {
    "name": "Reservebenken",
    "showID": 1234
  }
]
```

## /api/show/[id]

Displays a specific show

Example `GET /api/show/6969`
```json
{
  "name": "Garasjen",
  "showID": 6969,
}
```

## /api/post/

Displays a collection of posts (newest first)

Options: type (all, broadcast etc), show, limit, page/skip/offset, before, after

The default limit is 50, and maximum limit is 200.

Example `GET /api/post/?type=all&limit=2&before=2015-02-13`
```json
[
  {
    "name": "Garasjen bytter navn",
    "showID": 6969,
    "postID": 004314,
    "datetime": "2015-02-07 17:31:04",
    "author": "Trygve Wiig",
    "tags": ["sending", "blog", "kultur"],
    "content": {
      "broadcast": {
        "broadcastID": 002124,
        "name": "Phet sending"
      },
      <sir-trevor element1>: <content>,
      <sir-trevot element2>: <content>,
      ...
    }
  },
  {
    "name": "Tor vinner Tour!",
    "showID": 1234,
    "postID": 004313,
    "datetime": "2015-02-05 14:02:31",
    "author": "Jonas Strømsodd",
    "tags": ["blog", "sport"],
    "content": {
      <sir-trevor element1>: <content>,
      <sir-trevot element2>: <content>,
      ...
    }
  }
]
```

Another example: `GET /api/post/?type=all&show=6969&limit=2&before=2015-02-13`
```json
[
  {
    "name": "Garasjen bytter navn",
    "showID": 6969,
    "postID": 004314,
    "datetime": "2015-02-07 17:31:04",
    "author": "Trygve Wiig",
    "tags": ["sending", "blog", "kultur"],
    "content": {
      "broadcast": {
        "broadcastID": 002124,
        "name": "Phet sending"
      },
      <sir-trevor element1>: <content>,
      <sir-trevot element2>: <content>,
      ...
    }
  },
  {
    "name": "Tesla versjon 3.1.0.71 er her!",
    "showID": 6969,
    "postID": 004311,
    "datetime": "2015-02-05 11:01:47",
    "author": "Trygve Wiig",
    "tags": ["blog", "kultur"],
    "content": {
      <sir-trevor element1>: <content>,
      <sir-trevot element2>: <content>,
      ...
    }
  }
]
```

## /api/post/[postID]

Displays a specific post

Example `GET /api/post/004314/`
```json
{
  "name": "Garasjen bytter navn",
  "showID": 6969,
  "postID": 004314,
  "datetime": "2015-02-07 17:31:04",
  "author": "Trygve Wiig",
  "tags": ["sending", "blog", "kultur"],
  "content": {
    "broadcast": {
      "broadcastID": 002124,
      "name": "Phet sending"
    },
    <sir-trevor element1>: <content>,
    <sir-trevot element2>: <content>,
    ...
  }
}
```

## /api/broadcast/

Displays a collection of broadcasts (newest first)

Options: show, limit, page/skip/offset, before, after

The default limit is 50, and maximum limit is 200.

Example `GET /api/broadcast/?show=6969&limit=2&before=2015-02-13`

```json
[
  {
    "name": "Garasjen bytter navn",
    "showID": 6969,
    "datetime": "2015-02-07 17:00:00",
    "author": "Trygve Wiig",
    "broadcastID": 002124,
    "URL": "http://pappagorg.radiorevolt.no/ondemand/RR-EKROLL_66AB11DAEF1C47AC9964DC99BA0794B7.MP3"
  },
  {
    "name": "Vi er kule",
    "showID": 6969,
    "datetime": "2015-02-01 17:00:00",
    "author": "Trygve Wiig",
    "broadcastID": 002012,
    "URL": "http://pappagorg.radiorevolt.no/ondemand/RR-JERVI_2BB0C372607D4E748E5CA1EE6FF4C219.MP3"
  }
]
```