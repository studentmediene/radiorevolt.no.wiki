We have four main API endpoints: `/api/user/[id]`, `/api/program/[id]`, `/api/broadcast/[id]` and `/api/post/[id]`

The id at the end of all endpoints is optional. If you do not include the id, you can use `POST` to create a new object and `GET` to receive a list of all the objects. If you include the id you can use `GET` to receive the object with that id, `PUT` to update the object with that id, and `DELETE` to delete the object with that id.

## /api/user

This is the API-endpoint for registered users.

<dl>
  <dt>username</dt>
  <dd>A unique string to identify the user.</dd>

  <dt>password</dt>
  <dd>A stored hash of the users password, used for authentication (login).</dd>

  <dt>createdAt</dt>
  <dd>Date and time when the user was created (auto generated, not editable)</dd>

  <dt>createdBy</dt>
  <dd>username of the user that created the user.</dd>

  <dt>name</dt>
  <dd>The full name of the user</dd>

  <dt>active</dt>
  <dd>A boolean field representing the active status of the user, used for authorization.</dd>
</dl>

```
{
  "username": "trygwii",
  "password": "$1$O3JMY.Tw$AdLnLjQ/5jXF9.MTp3gHv/",
  "createdAt": "2012-02-05 21:40:02",
  "createdBy": "sekse",
  "name": "Trygve Wiig",
  "active": true
}
```

## /api/program

This is the API-endpoint for the (current and past) shows aired at Radio Revolt.

<dl>
  <dt>id</dt>
  <dd>A unique string to identify the show.</dd>

  <dt>showID</dt>
  <dd>The ID of the show in Digas (radio software)</dd>

  <dt>createdAt</dt>
  <dd>Date and time when the show was created (auto generated, not editable)</dd>

  <dt>createdBy</dt>
  <dd>username of the user that created the show.</dd>

  <dt>name</dt>
  <dd>The name of the show.</dd>

  <dt>slug</dt>
  <dd>A unique URL-friendly representation of the name (preferably auto-generated).</dd>

  <dt>archived</dt>
  <dd>A boolean field representing the show is archived (not longer being produced) or not.</dd>

  <dt>hasPodcasts</dt>
  <dd>A boolean field representing if the show has podcasts or not.</dd>

  <dt>lead</dt>
  <dd>A short (less than 140 characters) description of the show.</dd>

  <dt>body</dt>
  <dd>A longer description of the show (less than 400 characters)</dd>

  <dt>image</dt>
  <dd>The profile picture of the show.</dd>

</dl>

```
{
  "id": "ba9f07d8c3531d21368d09ab48b640ee7b92478d",
  "showID": 2214,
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

This is the API-endpoint for episodes of a show, sorted by time aired.

<dl>
  <dt>id</dt>
  <dd>A unique string to identify the episode.</dd>

  <dt>broadcastID</dt>
  <dd>The ID of the episode in Digas (radio software)</dd>

  <dt>createdAt</dt>
  <dd>Date and time when the episode was created (auto generated, not editable)</dd>

  <dt>createdBy</dt>
  <dd>username of the user that created the episode.</dd>

  <dt>title</dt>
  <dd>The title of the episode.</dd>

  <dt>lead</dt>
  <dd>A short (less than 140 characters) description of the episode.</dd>

  <dt>show</dt>
  <dd>The id of the show that the episode belongs to.</dd>

  <dt>airedAt</dt>
  <dd>The date and time when the episode was first aired.</dd>

  <dt>podcastURL</dt>
  <dd>The URL to the podcast-mp3 (episode without music). Empty string if the show does not make podcasts.</dd>

  <dt>onDemandURL</dt>
  <dd>The URL to the "on demand"-mp3 (episode with music)</dd>
</dl>

```
{
  "id": "a7813247d8cba9f068d09ab48b93531d2b640ee7",
  "broadcastID": 3664,
  "createdAt": "2016-03-21 19:14:08",
  "createdBy": "trygwii",
  "title": "Alle elsker påska",
  "lead": "Øivind får hjelp av Torstein til å dra i gang påska.",
  "show": "e3478a9fa781b9e29ab48b3531d2c7d8d0b64006",
  "airedAt": "2016-03-21 17:00:00",
  "podcastURL": "http://pappagorg.radiorevolt.no/podkast/Alle%20elsker%20mandag%2021.03.2016.MP3",
  "onDemandURL": "http://pappagorg.radiorevolt.no/ondemand/RR-JERVI_804B40AF9B904DD3BFDED7E160F49D22.MP3"
}
```

## /api/post

This is the API-endpoint for posts.

<dl>
  <dt>id</dt>
  <dd>A unique string to identify the user.</dd>

  <dt>publishAt</dt>
  <dd>Date and time when the post should be published (past or future).</dd>

  <dt>createdAt</dt>
  <dd>Date and time when the post was created (auto generated, not editable)</dd>

  <dt>createdBy</dt>
  <dd>username of the user that created the post.</dd>

  <dt>title</dt>
  <dd>The title of the post</dd>

  <dt>slug</dt>
  <dd>A unique URL-friendly representation of the name (preferably auto-generated).</dd>

  <dt>show</dt>
  <dd>The id of the show that the post belongs to. Empty string if it does not belong to any show.</dd>

  <dt>content</dt>
  <dd>A blob of the sir-Trevor elements.</dd>
</dl>

```
{
  "id": "d9068ba78d81a3dab47640ec2b8be75313249f09",
  "publishAt": "2016-06-18 15:00:00",
  "createdAt": "2016-16-17 14:38:41",
  "createdBy": "trygwii",
  "title": "Garasjen er det kuleste radioprogrammet",
  "slug": "garasjen-er-det-kuleste-radioprogrammet",
  "show": "b8d90681a7bb753093da4764d8a89f0ec2b1324e",
  "content": "..."
}
```
