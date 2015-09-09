-static

  audio file

  vector paths per element

  colours

-dynamic

json example:

    {
        graphics: {
            elements:[
                {
                    type:vectorpath, 
                    points:[{x:1,y:2}, {x:234, y:3445} ...], 
                    audioReactMode:"sizeReactsToVolume"
                },
                {type:rectangle, x= ....},  //evtl
                ....
            ],
            background: "#ffffff",
            ...
       },
       audio:{
           file: database_id
       }
    }