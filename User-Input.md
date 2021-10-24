# Handling User Input

The PicoSystem offers users a directional controller pad and A/B/X/Y buttons for user input. The power button is not considered for user input.

picosystem-demo will move a cursor according to the user's input from the directional pad, and allows the user to hold down a direction to rapidly move the cursor. This requires not only reacting to button press actions when the user first holds down a button, but requires handling the button continuing to be held and considering this to be an input action as well.


## Handling Button Presses

Pressing the A/B/X/Y buttons causes the currently selected sphere to move right/down/up/left and swap with the adjacent sphere. This happens only once when a user presses a button, and is easily handled during the [`update`](https://github.com/deckerego/picosystem-demo/blob/main/src/match3.cpp#L71) call with:
```
if(buttons.pressed & Button::Y) field.swap(cursor.location, {cursor.location.first - 1, cursor.location.second});
if(buttons.pressed & Button::A) field.swap(cursor.location, {cursor.location.first + 1, cursor.location.second});
if(buttons.pressed & Button::B) field.swap(cursor.location, {cursor.location.first, cursor.location.second + 1});
if(buttons.pressed & Button::X) field.swap(cursor.location, {cursor.location.first, cursor.location.second - 1});
```

Note that the button presses are determined with:
```
buttons.pressed & Button::B
```
It is important to note this is a _logical_ AND operation, not a _conditional_ AND operation. `buttons.pressed` provides a bitmap of the buttons currently being pressed, and the logical AND operation allows you to determine which button press this is. If any button is pressed, `buttons.pressed` will have a non-zero value.


## Debouncing DPad Input

When the up/down/left/right buttons are held down, the cursor moves in the corresponding direction. This can happen multiple times per press; if the user holds down a direction, the cursor will move every 200 milliseconds.

At first we may consider the following code to do this:
```
if(buttons.state & Button::DPAD_LEFT)       cursor.location.first -= cursor.location.first   > 0 ? 1 : 0;
if(buttons.state & Button::DPAD_RIGHT) cursor.location.first += cursor.location.first   < (FIELD_COLS - 1) ? 1 : 0;
if(buttons.state & Button::DPAD_DOWN)  cursor.location.second += cursor.location.second < (FIELD_ROWS - 1) ? 1 : 0;
if(buttons.state & Button::DPAD_UP)    cursor.location.second -= cursor.location.second > 0 ? 1 : 0;
```

Unlike `buttons.pressed`, `buttons.state` provides the current _state_ of the buttons and not just if they were initially pressed. The above code will scroll the cursor across the field if the user holds down a dpad button, however this will happen *very* rapidly and won't wait 200 milliseconds before moving the cursor to the next sphere.

If we want to slow things down and only check user input on a regular interval, we need to consider _debouncing_ the input. A good debouncer will monitor when an input was last activated, monitor for changes in state, and conditinally react to both in order to "even out" changes in input and avoid the same command being issued twice.

picosystem-demo implements a very simple debouncing algorithm in order to keep the code succinct. It is possible to jump more than once space at a time with the given naive implementation, however it does slow down user input so the cursor doesn't race across the screen. Given the global variable `debounce_start` and the global constant `DEBOUNCE_INTERVAL` which is set to 200 milliseconds:
```
if(debounce_start < time) {
  bool pressed = true;
  if(buttons.state & Button::DPAD_LEFT)       cursor.location.first -= cursor.location.first   > 0 ? 1 : 0;
  else if(buttons.state & Button::DPAD_RIGHT) cursor.location.first += cursor.location.first   < (FIELD_COLS - 1) ? 1 : 0;
  else if(buttons.state & Button::DPAD_DOWN)  cursor.location.second += cursor.location.second < (FIELD_ROWS - 1) ? 1 : 0;
  else if(buttons.state & Button::DPAD_UP)    cursor.location.second -= cursor.location.second > 0 ? 1 : 0;
  else pressed = false;

  if(pressed) debounce_start = time + DEBOUNCE_INTERVAL;
}
```

This algorithm will check for the button state only once every 200 milliseconds after the user has pressed a button. This allows a button to be held down, but does not rapidly check on every `update` cycle.

For a superior implementation of a debounce algorithm, definitely check out [Adafruit's debounce library](https://github.com/adafruit/Adafruit_CircuitPython_Debouncer/blob/main/adafruit_debouncer.py) for inspiration.
