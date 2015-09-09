Welcome to the SingingFaces wiki!


App
---

class recorder {
   start
   stop
   reset
   save
   cancel
}

class player {
   playback
   setSpeed
}

class face {
   paint
   touchReact
   audioReact
   sensorReact
}

class faceEditor {
   elements[n]
   jsonParse
   save
   delete
}

class webClient {
   saveFace
   syncToServer
   deleteFace
   makeUser
   loadFace
   deleteOnServer
} 


Server
------
api 
  /user -> post = create / get = by slug / delete / update
  /user/face/?
  /face -> post = create / get = by slug / delete / update
models
  user
  face