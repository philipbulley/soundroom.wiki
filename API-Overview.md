# Socket vs RESTful HTTP

It is tempting to just abandon REST and do everything via web sockets as we're probably not so dependent on client-side caching of API responses. But at the same time it's probably counter intuitive to re-invent what we get with RESTful architecture for basic CRUD operations. So, I'm thinking we use REST for the usual CRUD operations on our models and use web sockets for relatively lightweight UI updates of data (in most cases already loaded via REST API) and everything to do with playback controls + the currently playing track.


# REST Endpoint Overview

## /playlists

**GET**

* Get all playlists/rooms to display on the playlist menu page.

## /playlists/:playlistId

**GET**

* Get all playlist data including full track listing.
* Use when entering a playlist/room.

**PUT / PATCH**

* Updates fields on a playlist.
* Supports partial objects (ie. only fields which require updating)

**DELETE**

* Remove a playlist from the app.
* _Not sure where this functionality will live in the UI? Should there be any permissions restriction on deleting playlists? Only allow deletion of playlists with no current users?_

## /playlists/:playlistId/tracks

**GET**

* Get an individual track in the context of the playlist including it's upvotes

**POST**

* Add a track to a playlist using the track's foreign ID

## /search/:terms

**GET**

* Gets the results of a search based on the `terms`





# Web Socket Event Overview

## Client -> Server

**playlist.play**

* Starts playback of a playlist referenced by it's ID

**playlist.pause**

* Pauses playback of a playlist referenced by it's ID

**playlist.track.upvote**

* Upvotes a track on a playlist

**playlist.track.veto**

* Vetos a track on a playlist

**server.user.enter** :grey_question:

* Emitted when a user has entered the app

**server.user.exit** :grey_question:

* Emitted when a user has _explicitly_ left the app
* _Do we also need to somehow timeout a user? Via ping? Existence of socket connection?_

**server.volume**

* Allows client to control the output volume (See [#5](https://github.com/milkisevil/spotidrop/issues/5))


## Server -> Client

**playlist.onPlay**

* When a track begins playback (ie. resumed or a new track started)
* Payload: Fully formed `Track` object

**playlist.onPause**

* When the playlist is paused
* Payload: Fully formed `Track` object

**playlist.tracks.onChange**

* When the playlist order has been altered due to an upvote, completion, veto, adding or removing a track
* Payload: Object containing a top-level reason for update (ie. 'completion', 'upvote', etc) and ID of the track concerned. Also array of track IDs + upvotes (not full track objects), client can use this to re-order existing playlist. If client requires any `Track` objects not already in memory (previously from GET playlist), it can request individual `Track` objects.

* :bulb: _We could send out super-lightweight deltas to update client state, but currently thinking we go with an approach where playlist ordering is explicit to avoid any concurrency/race condition style issues._

**server.user.onChange**

* When a user enters or exits the app.
* Payload: Array of `User` objects (without any private tokens, etc). Client can diff the before/after to determine user enter/exit.

**server.onVolume**

* When the output volume of the server has been set/changed (See [#5](https://github.com/milkisevil/spotidrop/issues/5))