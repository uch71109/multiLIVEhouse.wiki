# Get Started

This section will introduce how to init a SDK player. SDK player provides general control api, such as play, pause and stop and event triggers. 

# Html Sample

Below is a html sample which import Strass SDK and index.js, index.js will introduce how to use Straas SDK.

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

In index.js, it writes code as below to get player instance.

```js
// First, get Straas instance using window.StraaS 
var StraaS = window.StraaS
// Second, get player from StraaS.Player
var Player = StraaS.Player
// Last, init the player
Player = new Player(Argument1, Argument2, Argument3);
```

## Init player

After get Straas player instance, you need to init it.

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
    - loopPlay
        - Player.LoopPlay.YES
        - Player.LoopPlay.NO (default)

    - autoPlay
        - Player.AutoPlay.YES
        - Player.AutoPlay.NO (default)

    - playlistMenu
        - Player.PlaylistMenu.YES (default)
        - Player.PlaylistMenu.NO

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
              code: Player.ErrorReasonCode.NOT_FOUND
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

* **onVideoChange**
     
    This event only trigger when type is Player.Type.PLAYLIST

    - target: player
        - The player object

    - body：
        - video
            - id：It means id of this video

* **onError**：

    This event will trigger when error happened.

    - target: player
        - The player object
    
    - body：
        - code
            - Player.ErrorReasonCode.UNAUTHORIZED：You haven't logged in
            - Player.ErrorReasonCode.FORBIDDEN：You have logged in, but you don't have permission
            - Player.ErrorReasonCode.NOT_FOUND：The resource is not found
        - reason：Error message

## Get iframe from player

You can get iframe object from player instance.

```js
var iframe = player.getIframe()
```

## Sample Code (index.js)

```js
// index.js
var player

window.StraaSOnInit = function StraaSOnInit() {
  console.log('onInit called')

  // Get straas player
  var StraaS = window.StraaS
  var player = StraaS.Player

  player = new Player('#player', {
    type: Player.Type.PLAYLIST,
    id: '84HhWLCK',
    accountId: 'straas.io'
    token: 'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9',
    playerVars: {
      loopPlay: Player.LoopPlay.YES,
      autoPlay: Player.AutoPlay.YES,
      playlistMenu: Player.PlaylistMenu.YES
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
              code: Player.ErrorReasonCode.NOT_FOUND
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
