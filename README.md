# Quake

A Quake port designed for running in pure JavaScript pre-ECMAScript 2015 (no WebAssembly).

## Links:

- [Quake](https://lrusso.github.io/Quake1/Quake1.htm)
- [Quake online demo](https://lrusso.github.io/Quake1/Quake1.htm?demo)

## How to use it:

Examples of loading local and online files can be found [here](https://github.com/lrusso/Quake1/blob/master/Quake1.htm#L260-L335) and [here](https://github.com/lrusso/Quake1/blob/master/Quake1.htm#L149-L229).

```js
embedQuake({
  container: "game",
  gameFile: pakFile,
  screenSize: 100,
  gamma: 1,
  mouseSpeed: 3,
  soundEnabled: true,
  soundVolume: 0.7,
  musicVolume: 1,
  alwaysRun: true,
  invertMouse: false,
  lookspring: false,
  lookstrafe: false,
  crosshair: false,
  playerName: "player",
  shirtColor: 0,
  pantsColor: 0,
  attack: [],
  changeWeapon: "Slash",
  jump: "Space",
  forward: "KeyW",
  back: "KeyS",
  turnLeft: [],
  turnRight: [],
  run: "ShiftLeft",
  stepLeft: "KeyA",
  stepRight: "KeyD",
  sidestep: "AltLeft",
  lookUp: ["KeyQ", "PageDown"],
  lookDown: ["KeyZ", "Delete"],
  centerView: "End",
  mouseLook: "Backslash",
  keyboardLook: "Insert",
  swimUp: [],
  swimDown: [],
  weapon1: "Digit1",
  weapon2: "Digit2",
  weapon3: "Digit3",
  weapon4: "Digit4",
  weapon5: "Digit5",
  weapon6: "Digit6",
  weapon7: "Digit7",
  weapon8: "Digit8",
  showScores: "Tab",
  chat: "KeyT",
  help: "F1",
  save: "F2",
  load: "F3",
  options: "F4",
  multiplayer: "F5",
  quickSave: "F6",
  quickLoad: "F9",
  quit: "F10",
  zoom: "F11",
  screenshot: "F12",
  pause: "Pause",
  console: "Backquote",
  larger: ["Equal", "NumpadAdd"],
  smaller: "Minus",
  cbStarted: function cbStarted() {
    console.log("Quake started.")
  },
})
```

Each key is a `KeyboardEvent.code`, or an array of them (an empty array leaves the action without a key).

| Parameter    |     Type      | Required | Default value | Description                                          |
| :----------- | :-----------: | :------: | :-----------: | :--------------------------------------------------- |
| container    |    string     |   yes    |       –       | Target element ID.                                   |
| gameFile     |  ArrayBuffer  |   yes    |       –       | PAK file.                                            |
| screenSize   |    number     |    no    |      100      | Screen size, from 30 to 120 (120: no status bar).    |
| gamma        |    number     |    no    |       1       | Brightness, from 0.5 (brightest) to 1.               |
| mouseSpeed   |    number     |    no    |       3       | Mouse speed, from 1 to 11.                           |
| soundEnabled |    boolean    |    no    |     true      | Sound on at start (false starts muted).              |
| soundVolume  |    number     |    no    |      0.7      | Sound effects volume, from 0 to 1.                   |
| musicVolume  |    number     |    no    |       1       | CD music volume, from 0 to 1.                        |
| alwaysRun    |    boolean    |    no    |     true      | Always run.                                          |
| invertMouse  |    boolean    |    no    |     false     | Invert the mouse.                                    |
| lookspring   |    boolean    |    no    |     false     | Center the view when mouse look is released.         |
| lookstrafe   |    boolean    |    no    |     false     | Strafe with the mouse while mouse look is held.      |
| crosshair    |    boolean    |    no    |     false     | Show the crosshair.                                  |
| playerName   |    string     |    no    |    player     | Player name, up to 15 characters.                    |
| shirtColor   |    number     |    no    |       0       | Shirt color, from 0 to 13.                           |
| pantsColor   |    number     |    no    |       0       | Pants color, from 0 to 13.                           |
| attack       | string, array |    no    |       –       | Attack (the left mouse button too).                  |
| changeWeapon | string, array |    no    |       /       | Next weapon.                                         |
| jump         | string, array |    no    |     Space     | Jump, swim up.                                       |
| forward      | string, array |    no    |       W       | Move forward.                                        |
| back         | string, array |    no    |       S       | Move backward.                                       |
| turnLeft     | string, array |    no    |       –       | Turn left.                                           |
| turnRight    | string, array |    no    |       –       | Turn right.                                          |
| run          | string, array |    no    |     Shift     | Run while held.                                      |
| stepLeft     | string, array |    no    |       A       | Strafe left.                                         |
| stepRight    | string, array |    no    |       D       | Strafe right.                                        |
| sidestep     | string, array |    no    |      Alt      | Strafe while held (with the turn keys).              |
| lookUp       | string, array |    no    | Q, Page Down  | Look up.                                             |
| lookDown     | string, array |    no    |   Z, Delete   | Look down.                                           |
| centerView   | string, array |    no    |      End      | Center the view.                                     |
| mouseLook    | string, array |    no    |      \        | Mouse look while held (the middle mouse button too). |
| keyboardLook | string, array |    no    |    Insert     | Keyboard look while held.                            |
| swimUp       | string, array |    no    |       –       | Swim up.                                             |
| swimDown     | string, array |    no    |       –       | Swim down.                                           |
| weapon1      | string, array |    no    |       1       | Axe.                                                 |
| weapon2      | string, array |    no    |       2       | Shotgun.                                             |
| weapon3      | string, array |    no    |       3       | Double-barrelled shotgun.                            |
| weapon4      | string, array |    no    |       4       | Nailgun.                                             |
| weapon5      | string, array |    no    |       5       | Super nailgun.                                       |
| weapon6      | string, array |    no    |       6       | Grenade launcher.                                    |
| weapon7      | string, array |    no    |       7       | Rocket launcher.                                     |
| weapon8      | string, array |    no    |       8       | Thunderbolt.                                         |
| showScores   | string, array |    no    |      Tab      | Scores while held.                                   |
| chat         | string, array |    no    |       T       | Send a message.                                      |
| help         | string, array |    no    |      F1       | Help.                                                |
| save         | string, array |    no    |      F2       | Save game.                                           |
| load         | string, array |    no    |      F3       | Load game.                                           |
| options      | string, array |    no    |      F4       | Options.                                             |
| multiplayer  | string, array |    no    |      F5       | Multiplayer.                                         |
| quickSave    | string, array |    no    |      F6       | Quick save.                                          |
| quickLoad    | string, array |    no    |      F9       | Quick load.                                          |
| quit         | string, array |    no    |      F10      | Quit.                                                |
| zoom         | string, array |    no    |      F11      | Zoom in and out.                                     |
| screenshot   | string, array |    no    |      F12      | Screenshot.                                          |
| pause        | string, array |    no    |     Pause     | Pause.                                               |
| console      | string, array |    no    |    `` ` ``    | Console.                                             |
| larger       | string, array |    no    |     =, +      | Larger view.                                         |
| smaller      | string, array |    no    |       -       | Smaller view.                                        |
| cbStarted    |   function    |    no    |       –       | Called on game start.                                |

## Special keys:

| Action          | macOS Shortcut | Windows Shortcut | Safari Shortcut |
| :-------------- | :------------: | :--------------: | :-------------: |
| Save game       |  Command + 1   |     Ctrl + 1     |    Ctrl + 1     |
| Load game       |  Command + 2   |     Ctrl + 2     |    Ctrl + 2     |
| Toggle sound    |  Command + 3   |     Ctrl + 3     |    Ctrl + 3     |
| Fullscreen mode |  Command + F   |     Ctrl + F     |    Ctrl + F     |

## Based on the work of:

https://github.com/Triang3l/WebQuake
