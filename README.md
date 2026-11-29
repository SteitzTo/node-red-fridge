# node-red-fridge

Hi,

At home I often had the problem, the door of the fridge in the cellar don't close exactly, thie failure is very power consuming and result in a total icy fridge.

There is no notification or alarm on the fridge, when thats happend.

It would be nice if Alexa reminds you that the door is not correctly closed.

# Dependencies:

[node-red-contrib-dirigera-plus](https://flows.nodered.org/node/node-red-contrib-dirigera-plus)

[node-red-contrib-alexa-remote2-applestrudel](https://flows.nodered.org/node/node-red-contrib-alexa-remote2-applestrudel)

# Hardware

a IKEA DIGIGERA Hub

a IKEA MYGGBETT Door Sensor

<img width="1276" height="348" alt="Zwischenablage_11-29-2026_04" src="https://github.com/user-attachments/assets/e8f8a82b-d97e-41a5-8609-de95e83e8343" />



After the Door from the Fridge is open, the trigger is switch and waiting 2 minutes befor my Parents Alexa say: 
"Hello, the Fridge Door ist open.
After 15 Sec, if the door is not closed meanwhile, Alexa speak again. It continues till the door is closed.



I hope anybody help this.
Greetings Torsten

