Name: Damian Gatica Mendoza
Period: Your Period

BCM Pins Used:
LED_PIN = 17
BUTTON_PIN = 27

Reflection:

The LED wiring was the easiest part to understand. The button wiring needed more attention because I had to make sure the resistor and GPIO pin were connected correctly.

3.3V is used because Raspberry Pi GPIO pins use 3.3V logic and using 5V could damage the board.

A resistor is used with the LED to limit the current and protect both the LED and the Raspberry Pi.

If the wrong BCM pin number is used, the LED or button may not work because the code will be looking at the wrong pin.

GPIO.cleanup() resets the GPIO pins when the program ends so future programs work correctly.
