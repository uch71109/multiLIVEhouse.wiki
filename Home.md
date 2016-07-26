# Get Started

This section will introduce how to init a SDK player. SDK player provides general control api, such as play, pause and stop and event triggers. 

# Html Sample

Below is a html sample which import Strass SDK and index.js, index.js will introduce how to get player from Straas SDK.

```js
<!DOCTYPE html>
<html>
  <head> <meta charset="utf-8"> </head>
  <body>
    <div id="player"></div>
    <script src="//app.straas.net/straas_sdk" async></script>
    <script src="./index.js"></script>
  </body>
</html>
```

## Import Strass SDK

```js
<script src="//app.straas.net/straas_sdk" async></script>
```

## How to use Strass SDK

```js
// First, get Straas instance using window.StraaS 
var StraaS = window.StraaS
// Second, get player from StraaS.Player
var Player = StraaS.Player
// Last, init the player
Player = new Player(Argument1, Argument2, Argument3);
```

## Init player

```js
Player = new Player(Argument1, Argument2, Argument3);
```

Argument1 is parent DOM of the embedded iframe, in this example is div tag "player".
Here select it via "#player" and indicates it to Parameter1.

```js
player = new Player('#player', ... , ...);
```

Argument2 is an object with all the required and optional configuration related to video.**


```js
player = new Player('#player', {
    type: Player.Type.PLAYLIST,
    id: '84HhWLCK', 
    accountId: 'straas.io',
    token: 'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9',
    playerVars: {
      loopPlay: Player.LoopPlay.YES, 
      autoPlay: Player.AutoPlay.YES,
      playlistMenu: Player.PlaylistMenu.YES }
}, ...)
```

* **type**

    - Player.Type.LIVE：Only single VOD

    - Player.Type.PLAYLIST：A list of VOD playlist

    - Player.Type.LIVE：A live stream

* **id** (required)：

    - It means video id, you can get it from Straas management.

* **accountId** (required)：
    - Put your Straas account id at this column.

* **token** (optional)：
    - Null when guest, guest does not have token. 
    - Get token from end-user to verify whether user has permission to see this video or not.
    - SDK will verify token when VOD need to check permission. 

* **playerVars** (optional)：
    - loopPlay：Player.LoopPlay.YES, Player.LoopPlay.NO (default)

    - autoPlay：Player.AutoPlay.YES, Player.AutoPlay.NO (default)

    - playlistMenu：Player.PlaylistMenu.YES (default), Player.PlaylistMenu.NO

Argument3 is event triggers. Get video changed event or error event.**

```js
player = new Player(..., ... , events: {
      onVideoChange: function onVideoChange(event) {
        console.log(event)
        /*
          {
            target: player
            body: {
              video: {
                id: '84HhWLCK'
              }
            }
          }
        */
      },
      onError: function onError(event) {
        console.log(event)
        /*
          {
            target: player
            body: {
              // code: Player.ErrorReasonCode.UNAUTHORIZED // meaning: You haven't logged in
              // code: Player.ErrorReasonCode.FORBIDDEN // meaning: You have logged in, but you don't have permission
              code: Player.ErrorReasonCode.NOT_FOUND // meaning: The resource is not found
              reason: 'Video 84HhWLCK not found'
            }
          }
        */

        // ok, now you can do something like this:
        if (Player.ErrorReasonCode.UNAUTHORIZED === event.body.code) {
          alert(event.body.reason)
        }
      },
    },
  }))
```      

## Sample Code

In index.js, first it gets player instance. After get straas player, you need to init it by injecting parameter.

```js
// index.js
var player

window.StraaSOnInit = function StraaSOnInit() {
  console.log('onInit called')

  // Get straas player
  var StraaS = window.StraaS
  var player = StraaS.Player

  // First argument is a string, which is a css selector, that indicates the parent DOM of the embbed iframe
  // Second argument is an object with all the required and optional configuration.
  // Initializing this constructor will create an <iframe>, which is StraaS player after SDK is downloaded.
  player = new Player('#player', {
    type: Player.Type.PLAYLIST, /* Player.Type.VIDEO (default), Player.Type.VIDEO, Player.Type.PLAYLIST */
    id: '84HhWLCK', // required, put <videoId>'84HhWLCK' for video, or <playlistId>'MNtwmJS4' for playlist
    accountId: 'straas.io', // required, please replace by your own accountId
    token: 'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9', // null, if guest
    playerVars: {
      loopPlay: Player.LoopPlay.YES, // Player.LoopPlay.YES, Player.LoopPlay.NO (default)
      autoPlay: Player.AutoPlay.YES, // Player.AutoPlay.YES, Player.AutoPlay.NO (default)
      playlistMenu: Player.PlaylistMenu.YES, // Player.PlaylistMenu.YES (default), Player.PlaylistMenu.NO
    },
    events: {
      onVideoChange: function onVideoChange(event) {
        console.log(event)
        /*
          {
            target: player
            body: {
              video: {
                id: '84HhWLCK'
              }
            }
          }
        */
      },
      onError: function onError(event) {
        console.log(event)
        /*
          {
            target: player
            body: {
              // code: Player.ErrorReasonCode.UNAUTHORIZED // meaning: You haven't logged in
              // code: Player.ErrorReasonCode.FORBIDDEN // meaning: You have logged in, but you don't have permission
              code: Player.ErrorReasonCode.NOT_FOUND // meaning: The resource is not found
              reason: 'Video 84HhWLCK not found'
            }
          }
        */

        // ok, now you can do something like this:
        if (Player.ErrorReasonCode.UNAUTHORIZED === event.body.code) {
          alert(event.body.reason)
        }

        // You can get DOM of iframe through player.getIframe()
        player.getIframe().style.border = '3px solid red'
      },
    },
  })
}
```
