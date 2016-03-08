The API is located at /api/[path]. The valid paths are documented here.

## GET /api/program/

Displays a collection of programs

Options: type (all, active, archived), limit, page/skip/offset

The default limit is 50, and maximum limit is 200.

Example `GET /api/program/?type=all&limit=2`
```json
[
  {
    "name": "Garasjen",
    "slug": "garasjen",
    "programID": 6969,
    "_id": "56d353c1397fd0b81159ceag"
  },
  {
    "name": "Reservebenken",
    "slug": "reservebenken",
    "programID": 1234,
    "_id": "56d359c1897fd0b81159ceag"
  }
]
```

## POST /api/program
Accepts a `json` payload and creates a `Program`. Example payload:

```json
{
  "name": "Garasjen",
  "programID": 6969,
}
```
the endpoint should return a status code depending on whether the `Program` was successfully created.



## GET /api/program/[id]

Displays a specific program

Example `GET /api/program/56d359c1397fd0b81159ceaf`
```json
{
  "name": "Garasjen",
  "programID": 6969,
  "_id": "56d359c1397fd0b81159ceaf"
}
```

## PUT /api/program/[programID]
Accepts a `json` payload and changes the details about a `Program`. Example payload:

```json
{
  "name": "Garasjen",
  "programID": 6969,
}
```
the endpoint should return a status code depending on whether the `Post` was successfully created.

## GET /api/post/

Displays a collection of posts (newest first)

Options: type (all, broadcast etc), program, limit, page/skip/offset, before, after

The default limit is 50, and maximum limit is 200.

Example `GET /api/post/?type=all&limit=2&before=2015-02-13`
```json
[
  {
    "name": "Garasjen bytter navn",
    "programID": 6969,
    "postID": 004314,
    "datetime": "2015-02-07 17:31:04",
    "author": "Trygve Wiig",
    "tags": ["sending", "blog", "kultur"],
    "broadcast": "56dd792c6b8ffbef1b6bbdb3",
    "content": {
      <sir-trevor element1>: <content>,
      <sir-trevot element2>: <content>,
      ...
    }
  },
  {
    "name": "Tor vinner Tour!",
    "programID": 1234,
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

Another example: `GET /api/post/?type=all&program=6969&limit=2&before=2015-02-13`
```json
[
  {
    "name": "Garasjen bytter navn",
    "programID": 6969,
    "postID": 004314,
    "datetime": "2015-02-07 17:31:04",
    "author": "Trygve Wiig",
    "tags": ["sending", "blog", "kultur"],
    "broadcast": "56dd792c6b8ffbef1b6bbdb3",
    "content": {
      <sir-trevor element1>: <content>,
      <sir-trevot element2>: <content>,
      ...
    }
  },
  {
    "name": "Tesla versjon 3.1.0.71 er her!",
    "programID": 6969,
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

## POST /api/post/

Accepts a payload to save new post to the database.

Example `POST /api/post/`
```json
{
  "name": "Garasjen bytter navn",
  "programID": 6969,
  "datetime": "2015-02-07 17:31:04",
  "author": "someuserid",
  "tags": ["sending", "blog", "kultur"],
  "broadcast": "56dd792c6b8ffbef1b6bbdb3",
  "content": {
      <sir-trevor element1>: <content>,
      <sir-trevot element2>: <content>,
      ...
  }
}
```
## PUT /api/post/[postID]

Accepts a `json` payload and changes the details about a `Post`.

Example `PUT /api/post/lq23479789asdfdsa`
```json
{
  "name": "Garasjen bytter navn",
  "programID": 6969,
  "datetime": "2015-02-07 17:31:04",
  "author": "someuserid",
  "tags": ["sending", "blog", "kultur"],
  "broadcast": "56dd792c6b8ffbef1b6bbdb3",
  "content": {
      <sir-trevor element1>: <content>,
      <sir-trevot element2>: <content>,
      ...
  }
}
```
## GET /api/post/[postID]

Displays a specific post

Example `GET /api/post/56d359c1397fd0b81159ceafc`
```json
{
  "_id": "56d359c1397fd0b81159ceaf",
  "name": "Garasjen bytter navn",
  "programID": 6969,
  "postID": 004314,
  "datetime": "2015-02-07 17:31:04",
  "author": "Trygve Wiig",
  "tags": ["sending", "blog", "kultur"],
  "broadcast": "56dd792c6b8ffbef1b6bbdb3",
  "content": {
      <sir-trevor element1>: <content>,
      <sir-trevot element2>: <content>,
      ...
    }
}
```

## GET /api/broadcast/

Displays a collection of broadcasts (newest first)

Options: program, limit, page/skip/offset, before, after

The default limit is 50, and maximum limit is 200.

Example `GET /api/broadcast/?program=6969&limit=2&before=2015-02-13`

```json
[
  {
    "name": "Garasjen bytter navn",
    "programID": 6969,
    "datetime": "2015-02-07 17:00:00",
    "author": "Trygve Wiig",
    "broadcastID": 002124,
    "URL": "http://pappagorg.radiorevolt.no/ondemand/RR-EKROLL_66AB11DAEF1C47AC9964DC99BA0794B7.MP3"
  },
  {
    "name": "Vi er kule",
    "programID": 6969,
    "datetime": "2015-02-01 17:00:00",
    "author": "Trygve Wiig",
    "broadcastID": 002012,
    "URL": "http://pappagorg.radiorevolt.no/ondemand/RR-JERVI_2BB0C372607D4E748E5CA1EE6FF4C219.MP3"
  }
]
```

## POST /api/broadcast/

Accepts a payload to save new broadcast to the database.

Example `POST /api/broadcast/`
```json
{
    "name": "Garasjen bytter navn",
    "programID": 6969,
    "datetime": "2015-02-07 17:00:00",
    "author": "Trygve Wiig",
    "broadcastID": 002124,
    "URL": "http://pappagorg.radiorevolt.no/ondemand/RR-EKROLL_66AB11DAEF1C47AC9964DC99BA0794B7.MP3"
}
```
## PUT /api/broadcast/[broadcastID]

Accepts a `json` payload and changes the details about a `Broadcast`

Example `PUT /api/broadcast/lq23479789asdfdsa`
```json
{
    "name": "Garasjen bytter navn",
    "programID": 6969,
    "datetime": "2015-02-07 17:00:00",
    "author": "Trygve Wiig",
    "broadcastID": "lq23479789asdfdsa",
    "URL": "http://pappagorg.radiorevolt.no/ondemand/RR-EKROLL_66AB11DAEF1C47AC9964DC99BA0794B7.MP3"
}
```
## GET /api/broadcast/[broadcastID]

Displays a specific broadcast

Example `GET /api/broadcast/56d359c1397fd0b81159ceafc`
```json
{
    "name": "Garasjen bytter navn",
    "programID": 6969,
    "datetime": "2015-02-07 17:00:00",
    "author": "Trygve Wiig",
    "broadcastID": "56d359c1397fd0b81159ceafc",
    "URL": "http://pappagorg.radiorevolt.no/ondemand/RR-EKROLL_66AB11DAEF1C47AC9964DC99BA0794B7.MP3"
}
```
