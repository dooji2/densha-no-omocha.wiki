## Creating Custom Trains

### 1. Train Model Files

- Place your train OBJ models anywhere you want, for this tutorial, place them in `assets/densha-no-omocha/trains`.

- Create a trains.json file, under the `densha-no-omocha` namespace. So, `assets/densha-no-omocha/trains.json`. This is required and it cannot be placed anywhere else.

- Paste this in the `trains.json` file:
```
{
    "your_unique_train_id": {
        "name": "Train Display Name", // REQUIRED
        "length": 24, // this is the length of your OBJ model in meters
        "icon": "densha-no-omocha:icon.png", // OPTIONAL - the icon - namespace:path - that will be used in the train list
        "description": "A description for your train", // OPTIONAL
        "flipv": true, // flips the UV coords
        "isReversed": false, // if you want to flip the model
        "heightOffset": 0.3, // unused for now, will be used for boarding (floor offset)
        "model": "densha-no-omocha:sometrain/trainthing.obj", // the namespace:path to your .obj file
        "doors": { // OPTIONAL, if you have doors specify the parts here
            "enabled": true,
            "slideDirection": "Z", // "X" for side-to-side, "Z" for front-back
            "doorParts": [
                {
                    "partName": "door1left",
                    "side": "LEFT", // side of train
                    "direction": "NEGATIVE", // towards what horizontal direction
                    "type": "POP_SLIDE" // POP_SLIDE pops out the doors then slides, SLIDE only slides; there are other types but they are not implemented yet
                },
                {
                    "partName": "door1right",
                    "side": "RIGHT",
                    "direction": "NEGATIVE",
                    "type": "POP_SLIDE"
                },
                {
                    "partName": "door2left",
                    "side": "LEFT",
                    "direction": "POSITIVE",
                    "type": "POP_SLIDE"
                },
                {
                    "partName": "door2right",
                    "side": "RIGHT",
                    "direction": "POSITIVE",
                    "type": "POP_SLIDE"
                }
            ]
        },
        "bogies": [
            { "model": "densha-no-omocha:sometrain/bogie.obj" } // will be used for both front and back, optional;
        ]
    }
}
```

Regarding interior lighting, have your inside of the train be called "int" (case insensitive) and it will automatically light up when the train is on a path.
As for bogies, you can also have custom insets or separate bogies (front & back):

```
    "bogies": [
      {
            "model": "densha-no-omocha:trains/toy_train/bogie.obj",
            "position": "FRONT",
            "inset": 0.1 // so 0.1 from train front, inwards
      },
      {
            "model": "densha-no-omocha:trains/toy_train/bogie_back.obj",
            "position": "REAR",
            "inset": 0.4
      }
    ]
```

### 2. Track Model Files

- Place your train OBJ models anywhere you want, for this tutorial, place them in `assets/densha-no-omocha/tracks`.

- Create a trains.json file, under the `densha-no-omocha` namespace. So, `assets/densha-no-omocha/tracks.json`. This is required and it cannot be placed anywhere else.

- Paste this in the `tracks.json` file:

```
{
    "some_cool_track": {
        "name": "Track Display Name", // REQUIRED
        "model": "densha-no-omocha:rails/rail.obj", // the namespace:path to your obj
	"repeatInterval": 1, // when can the rail part be repeated again (in meters)
        "icon": "densha-no-omocha:rails/toy_track_preview.png", // OPTIONAL - the namespace:path to your icon that will be used in the rail list
        "description": "A description for your track" // OPTIONAL
    }
}
```