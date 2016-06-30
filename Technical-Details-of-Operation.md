Client side:

The Arduino reads in 7 analogue values, 5 from the arm, 2 from the joystick. It then converts these numbers to parrellel binary and outputs these values on the digital out.pins form 53-35 are the 10 bit number representing the analogue value, 31-25 is a 4 bit address of the number.
(Each value has an address associated with it so the pi knows what is what)
pin 23 is a valid pin, showing if the digital output is valid or not
pin 21 is a ready pin which the pi controls, saying when it is ready for the next value.

When the Client Pi receives values it then sends the data via a TCP python script to the host.

Host Side:

The host receives these numbers, performs a moving average on the numbers then converts the values to PWM.
The host Pi uses a Adafruit PWM board to control all the servos.
https://learn.adafruit.com/adafruit-16-channel-servo-driver-with-raspberry-pi/overview