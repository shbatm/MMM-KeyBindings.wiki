The MMM-KeyBindings Module must be integrated into other modules in order for it to be useful.  See information below on how to receive key press events in your module.

### Detailed Reference
Refer to [`handleKeys.js`](https://github.com/shbatm/MMM-KeyBindings/blob/master/handleKeys.js) for source code and documentation for receiving and handling key press events in your module.

### Receiving Key Presses
When a key is pressed, this module will send a module notification on with the following properties (if the key is not a special key, handled by this module):
```js
notification: "KEYPRESS"
payload: {  CurrentMode: "DEFAULT",  // "Mode" or "Focus" to respond to
            KeyCode: "Enter",        // The plain text key name pressed
            KeyState: "KEY_PRESSED", // What happened
            Sender: "SERVER",        // Source of the input.
            Duration: 0.1234         // Duration of keypress (evdev only)
            SpecialKeys: [],         // Internal Module Processing (evdev only)
}
```

| Parameter     | Description
|---------------|------------
|`CurrentMode`  | The current "Mode" or "Focus". "DEFAULT" is the default mode. Your module should check the mode and respond appropriately. See Changing Modes below.
|`KeyCode`      | The plain text name of the key that was pressed. Remote control keys are normalized to the Standard Keyboard Enumeration where possible.
|`KeyState`     | The type of key press. Options are:<br />`KEY_PRESSED` - a normal key press.<br />`KEY_LONGPRESSED` - a long key press.<br />`KEY_UP` or `keyup` - key released*<br />`KEY_DOWN` or `keydown` - key pressed* down<br />`KEY_HOLD` - a key being held*<br />* Raw Mode Only
|`Sender`       | The sender either "SERVER" if sent by evdev or a keyboard connected to the server running the mirror; otherwise "LOCAL".

### Changing Focus
A module can request focus or a "Mode" change one of two ways: 

1. Send a notification to request it:
    ```js
    this.sendNotification("KEYPRESS_MODE_CHANGED","MODE NAME");
    ```

2. Adding an External Interrupt Special Key (`extInterruptX`) in this module's config:<br />This has the advantage that it will short-circuit all other modules and the mode will be changed before sending out the keypress.

All subsequent key presses will be sent with the new mode. Make sure to release the focus when done by sending a mode change of "DEFAULT" back.

### Example Implementation from [MMM-Carousel (shbatm fork)](https://github.com/shbatm/MMM-Carousel)

The example below allows for the arrow keys to move back and forth on the Carousel's slides.  It also will jump to the first slide on the `Home` key.

#### In Config
```js
// MMM-KeyBindings mapping.
keyBindingsMode: "DEFAULT",
keyBindings: { NextSlide: "ArrowRight", PrevSlide: "ArrowLeft", Slide0: "Home" }
```

#### Setup Function (Called from `start:`)
```js
/* Setup Key Bindings for the MMM-KeyBindings module */
setupKeyBindings: function () {
    this.currentKeyPressMode = this.config.keyBindingsMode;
    this.instance = (["127.0.0.1","localhost"].indexOf(window.location.hostname) > -1) ? "SERVER" : "LOCAL";
    this.reverseKeyMap = {};
    for (var eKey in this.config.keyBindings) {
        if (this.config.keyBindings.hasOwnProperty(eKey)) {
            this.reverseKeyMap[this.config.keyBindings[eKey]] = eKey;
        }
    }
},
```

#### In `notificationReceived` Function
```js
if (notification === "KEYPRESS" && (this.currentKeyPressMode === this.config.keyBindingsMode) && payload.KeyName in this.reverseKeyMap && payload.Sender === this.instance) {
    if (payload.KeyName === this.config.keyBindings.NextSlide) {
        // Go to next slide
    }
    else if (payload.KeyName === this.config.keyBindings.PrevSlide) {
        // Go to previous slide
    }
    else if (this.reverseKeyMap[payload.KeyName].startsWith("Slide")) {
        // Jump to a slide
    }
}
```
