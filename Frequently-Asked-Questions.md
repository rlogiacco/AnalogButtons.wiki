## How can I make the library react faster to button clicks?

How fast the library reacts depends on the `debounce` counter and how frequently you call the `check()` function. 
In the very likely hypothesis you are calling `check()` once per loop:

* if your `loop()` function gets executed once every _100ms_ and you have `debounce` set to **3** you need to hold the button for _300ms_ before it gets activated
* if you loop faster than 50 times per second (once every _20ms_) and have `debounce` set to **5** then it will trigger after _100ms_
* if a loop takes _50ms_ (20Hz) and you have **3** as `debounce` it will trigger after _150ms_

Please consider human reaction time is around _120-180ms_, so going faster than that is probably useless.