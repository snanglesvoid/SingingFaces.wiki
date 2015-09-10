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
* /user -> post = create / get = by slug / delete / update
* /user/face/?
* /face -> post = create / get = by slug / delete / update

### Models
* User
* Face