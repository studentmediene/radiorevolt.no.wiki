We have four main API endpoints: `/api/user/[id]`, `/api/program/[id]`, `/api/broadcast/[id]` and `/api/post/[id]`

The id at the end of all endpoints is optional. If you do not include the id, you can use `POST` to create a new object and `GET` to receive a list of all the objects. If you include the id you can use `GET` to receive the object with that id, `PUT` to update the object with that id, and `DELETE` to delete the object with that id.

## /api/user

This is the API-endpoint for registered users.

<dl>
  <dt>id</dt>
  <dd>A unique string to identify the program.</dd>

  <dt>username</dt>
  <dd>A unique string to identify the user.</dd>

  <dt>password</dt>
  <dd>A stored hash of the users password, used for authentication (login).</dd>

  <dt>createdAt</dt>
  <dd>Date and time when the user was created (auto generated, not editable)</dd>

  <dt>name</dt>
  <dd>The full name of the user</dd>

  <dt>active</dt>
  <dd>A boolean field representing the active status of the user, used for authorization.</dd>
</dl>

```
{
  "id": "31d21368dba9f07d8c3509ab48b640ee7b92478d",
  "username": "trygwii",
  "password": "$1$O3JMY.Tw$AdLnLjQ/5jXF9.MTp3gHv/",
  "createdAt": "2012-02-05 21:40:02",
  "name": "Trygve Wiig",
  "active": true
}
```

## /api/program

This is the API-endpoint for the (current and past) programs aired at Radio Revolt.

When getting a specific program (e.g: `GET /api/program/ba9f07d8c3531d2`) you also get an array of the posts belonging to that program.

<dl>
  <dt>id</dt>
  <dd>A unique string to identify the program.</dd>

  <dt>name</dt>
  <dd>The name of the program.</dd>

  <dt>slug</dt>
  <dd>A unique URL-friendly representation of the name (preferably auto-generated).</dd>

  <dt>digasShowID</dt>
  <dd>The ID of the program in Digas (radio software)</dd>

  <dt>image</dt>
  <dd>The profile picture of the program.</dd>

  <dt>createdAt</dt>
  <dd>Date and time when the program was created (auto generated, not editable)</dd>

  <dt>archived</dt>
  <dd>A boolean field representing the program is archived (not longer being produced) or not.</dd>

  <dt>createdBy</dt>
  <dd>username of the user that created the program.</dd>

  <dt>body</dt>
  <dd>A longer description of the program (less than 400 characters)</dd>

  <dt>lead</dt>
  <dd>A short (less than 140 characters) description of the program.</dd>
</dl>

```
{
  "id": "ba9f07d8c3531d21368d09ab48b640ee7b92478d",
  "digasShowID": 2214,
  "createdAt": "2012-02-03 12:59:54",
  "createdBy": "sekse",
  "name": "Fakta på Laurbær",
  "slug": "fakta-på-laurbær",
  "archived": true,
  "lead": "Det du ikke lærer i Fakta på Laurbær er ikke verdt å vite!",
  "body": "Opplever du til stadighet å måtte gjemme deg bak en øl/avis eller flåsete smil når diskusjonen rundt bordet står på som verst? Da er Fakta på laurbær programmet for deg! Vi gir deg et kort og hendig innblikk i alt som er verdt å vite, samtidig håper vi å gi deg nok retoriske tips og triks til stirre en variasjon av diskusjoner i hvitøyet og brilijere!"
}
```

## /api/broadcast

This is the API-endpoint for broadcasts of a program, sorted by time aired.

<dl>
  <dt>id</dt>
  <dd>A unique string to identify the broadcast.</dd>

  <dt>title</dt>
  <dd>The title of the broadcast.</dd>

  <dt>digasBroadcastID</dt>
  <dd>The ID of the broadcast in Digas (radio software)</dd>

  <dt>digasShowID</dt>
  <dd>The ID of the program in Digas (radio software)</dd>

  <dt>createdAt</dt>
  <dd>Date and time when the broadcast was created (auto generated, not editable)</dd>

  <dt>lead</dt>
  <dd>A short (less than 140 characters) description of the broadcast.</dd>

  <dt>program</dt>
  <dd>The id of the program that the broadcast belongs to.</dd>

  <dt>programName</dt>
  <dd>The name of the program that the broadcast belongs to.</dd>

  <dt>programSlug</dt>
  <dd>The slug of the program that the broadcast belongs to.</dd>

  <dt>podcastURL</dt>
  <dd>The URL to the podcast-mp3 (broadcast without music). Empty string if the program does not make podcasts.</dd>
</dl>

```
{
  "id": "a7813247d8cba9f068d09ab48b93531d2b640ee7",
  "digasBroadcastID": 3664,
  "digasShowID": 2214,
  "createdAt": "2016-03-21 19:14:08",
  "createdBy": "trygwii",
  "title": "Alle elsker påska",
  "lead": "Øivind får hjelp av Torstein til å dra i gang påska.",
  "program": "e3478a9fa781b9e29ab48b3531d2c7d8d0b64006",
  "programName": "Alle Elsker Mandag",
  "programSlug": "alle-elsker-mandag",
  "podcastURL": "http://pappagorg.radiorevolt.no/podkast/Alle%20elsker%20mandag%2021.03.2016.MP3",
}
```

## /api/post

This is the API-endpoint for posts.

<dl>
  <dt>id</dt>
  <dd>A unique string to identify the post.</dd>

  <dt>createdAt</dt>
  <dd>Date and time when the post was created (auto generated, not editable)</dd>

  <dt>publishAt</dt>
  <dd>Date and time when the post should be published (past or future).</dd>

  <dt>createdBy</dt>
  <dd>username of the user that created the post.</dd>

  <dt>title</dt>
  <dd>The title of the post</dd>

  <dt>image</dt>
  <dd>The header picture of the post.</dd>

  <dt>slug</dt>
  <dd>A unique URL-friendly representation of the name (preferably auto-generated).</dd>

  <dt>program</dt>
  <dd>The id of the program that the post belongs to. Empty string if it does not belong to any program.</dd>

  <dt>body</dt>
  <dd>A blob of the sir-Trevor elements.</dd>

  <dt>lead</dt>
  <dd>A short (less than 140 characters) summary of the post.</dd>
</dl>

```
{
  "id": "d9068ba78d81a3dab47640ec2b8be75313249f09",
  "publishAt": "2016-06-18 15:00:00",
  "createdAt": "2016-16-17 14:38:41",
  "createdBy": "trygwii",
  "image": "/uploads/cat.jpg",
  "title": "Garasjen er det kuleste radioprogrammet",
  "slug": "garasjen-er-det-kuleste-radioprogrammet",
  "program": "b8d90681a7bb753093da4764d8a89f0ec2b1324e",
  "lead": "...",
  "content": "..."
}
```
