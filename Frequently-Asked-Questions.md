The following is a list of frequently asked questions on the **AnalogButtons** library usage.

### How can I make the library react faster to button clicks?

How fast the library reacts depends on the `debounce` counter and how frequently you call the `check()` function. 
In the very likely hypothesis you are calling `check()` once per loop:

* if your `loop()` function gets executed once every _100ms_ and you have `debounce` set to **3** you need to hold the button for _300ms_ before it gets activated (that's a little _slow_ reaction time)
* if you loop faster than 50 times per second (once every _20ms_) and have `debounce` set to **5**, it will trigger after _100ms_ (this is because I limit the check frequency to 50Hz)
* if a loop takes _50ms_ (20Hz) and you have **4** as `debounce`, it will trigger after _200ms_

Please consider human reaction time is around _120-180ms_, so going faster than that is probably useless.

Reducing too much the `debounce` parameter is probably going to fire unwanted clicks.