#Software Architecture

## Client

    class recorder {
        start()
        stop()
        reset()
        save()
        cancel()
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

    class webClient { (http://learn.juce.com/doc/classInterprocessConnection.php)
        saveFace
        syncToServer
        deleteFace
        makeUser
        loadFace
        deleteOnServer
    } 

***

## Server

### API
#### User
* /getUser/:user
* /saveUser/:user
* /deleteUser/:user

#### Faces
* /getFaces/:user?
* /createFace
* /getFace/:face
* /saveFace/:face
* /deleteFace/:face

#### Favorites
* /getFavorites
* /addFavorite

### Models
* User
* Face