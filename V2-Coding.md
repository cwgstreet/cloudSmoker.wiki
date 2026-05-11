Parking Lot - delete later


Because USB provides excellent software visibility:

Consider adding *firmware test modes for analog debugging*.

Example:

* freeze SPI updates
* disable PWM
* sequential ADC capture
* quiet-mode acquisition

This can help isolate:

* digital coupling
* PWM contamination
* USB noise

far more effectively than hardware changes alone.  **Create debug library with functions to do this at start up?**