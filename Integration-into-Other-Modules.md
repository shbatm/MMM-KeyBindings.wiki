The MMM-KeyBindings Module must be integrated into other modules in order for it to be useful.  See information below on how to receive key press events in your module.

## Examples

See [MMM-Carousel w/ Navigation](https://github.com/shbatm/MMM-Carousel) and [MMM-OnScreenMenu](https://github.com/shbatm/MMM-OnScreenMenu) for example implementations.

## Setup in Your Module

In order for Key Bindings to work with your module, you must have the following:
1. A key map in your config/defaults.
2. A function in your module code to do something on a valid key press.
3. Declarations in your `notificationReceived` function.

1. Typical Key Map in config/defaults

```js
keyBindings: {
    enabled: true,
    // If you want a certain key to give your module "focus" set it here:
    takeFocus: { keyName: "Menu", keyState: "KEY_LONGPRESSED" },
    mode: "MYMODE", // The mode, once you have focus, or "DEFAULT" to respond to all keys
    multiInstance: true,
    map: { NextSlide: "ArrowRight", PrevSlide: "ArrowLeft" }
}
```

2. Function to handle a valid key press:

```js
validKeyPress: function(kp) {
    if (kp.keyName === this.config.keyBindings.NextSlide) {
        this.nextSlide();
    } else if (kp.keyName === this.config.keyBindings.PrevSlide) {
        this.previousSlide();
    } 
},
```

3. Declarations in your `notificationReceived` function:

```js
if (notification === 'MODULE_DOM_CREATED') {
    // Register Key Handler
    if (this.config.keyBindings.enabled && MM.getModules().filter(kb => kb.name === "MMM-KeyBindings").length > 0) {
        KeyHandler.register(this.name, {
            validKeyPress: (kp) => {
                this.validKeyPress(kp); // Your Key Press Function
            },
            onFocus: (kp) => {
                this.hasFocus(kp); // Do something when you get focus
            },
            onFocusReleased: (kp) => {
                this.lostFocus(); // Do something when focus is lost
            }
        });
        this.keyHandler = KeyHandler.create(this.name, this.config.keyBindings);
    }
}
if (this.keyHandler && this.keyHandler.validate(notification, payload)) { return; }
```

### Receiving Key Presses
When a key is pressed, this module will send a module notification on with the following properties (if the key is not a special key, handled by this module):
```js
notification: "KEYPRESS"
payload: {  currentMode: "DEFAULT",  // "Mode" or "Focus" to respond to
            keyCode: "Enter",        // The plain text key name pressed
            keyState: "KEY_PRESSED", // What happened
            sender: "SERVER"         // Source of the input.
            instance: "SERVER"       // Your current instance (Server or Local)
}
```

| Parameter     | Description
|:-------------:|------------
|`CurrentMode`  | The current "Mode" or "Focus". "DEFAULT" is the default mode. Your module should check the mode and respond appropriately. See Changing Modes below.
|`keyCode`      | The plain text name of the key that was pressed. Remote control keys are normalized to the Standard Keyboard Enumeration where possible.
|`keyState`     | The type of key press. Options are:<br />`KEY_PRESSED` - a normal key press.<br />`KEY_LONGPRESSED` - a long key press.<br />`KEY_UP` or `keyup` - key released*<br />`KEY_DOWN` or `keydown` - key pressed* down<br />`KEY_HOLD` - a key being held*<br />* Raw Mode Only
|`sender`       | The sender either "SERVER" if sent by evdev or a keyboard connected to the server running the mirror; otherwise "LOCAL".
|`instance` | The current instance, are you connected to the Mirror directly (SERVER) or are you on a remote web browser (LOCAL)

### Changing Focus
A module can request focus or a "Mode" change by sending a notification to request it:
    ```js
    this.sendNotification("KEYPRESS_MODE_CHANGED","MODE NAME");
    ```

All subsequent key presses will be sent with the new mode. Make sure to release the focus when done by sending a mode change of "DEFAULT" back.