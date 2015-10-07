  This device is capable of controlling 4 power plugs through an ethernet connection, it is used on wakeup time measurement tests combined with the luminosity sensors on the screen. 

<img src="http://www.neol.com/media/epowerswitch-4_front.jpg" width=400 height=300></img>

A route was created on arduino to control an input for this switch:

/wakeup

Input json:
```json
{"nplug":1,"ip":"10.0.2.110"}
```
This route receives which plug is going to be restarted and the ip address of the power switch.

Normally this route will output the following:
```json
{"done":1,"ms":368425}
```
Or in case of an error
```json
{"error": 1,"msg":"Message"}
```