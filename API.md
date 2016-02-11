The API is located at /api/[path]. The valid paths are documented here.

## /api/show/

Displays a collection of shows (newest first)

Options: all, active, archived, limit, page/skip/offset

The default limit is 50, and maximum limit is 200.

## /api/show/[id]

Displays a specific show

## /api/post/

Displays a collection of posts (newest first)

Options: type (all, broadcast etc), limit, page/skip/offset, before, after

The default limit is 50, and maximum limit is 200.

## /api/post/[showID]

Displays a collection of post of a specific show (newest first)

Options: type (all, broadcast etc), limit, page/skip/offset, before, after

The default limit is 50, and maximum limit is 200.

## /api/post/[postID]

Displays a specific post