# Replacing HF-LPT120A in a millheat heater generation 2
Replacing HF_LPT120A in a millheat heater generation 2 using a Wemos D1 mini and ESPhome

To check the generation of the heater:
serial number should start with SKAH/SKAI/SKAJ for generation 2.
SKAG is a generation 1 and this wont work. 

Check this post for connecting the Wemos D1 mini https://community.home-assistant.io/t/guide-millheat-hardware-modification-making-it-open-source/129800/34?u=jdolven

| Wemos D1 mini | Heater PCB| 
|---------------|-----------|
| GPIO 1 (TX)   | WTX       |
| GPIO 3 (RX)   | WRX       |
| GND           | GND       |
| 3.3V          | +3.3V     |


Wemos D1 mini

![Wemos D1 mini](https://github.com/JDolven/Replacing-HF_LPT120A-in-a-millheat-heater/blob/master/images/49e04de1a2714c724e1e8f7985998697575b1cde_2_327x499.jpeg)

Heater PCB

![Heater PCB](https://github.com/JDolven/Replacing-HF_LPT120A-in-a-millheat-heater/blob/master/images/77c588ed08144713a23d100717f7f262bf076259.jpeg)

Heater PCB with HF-LPT120A

![Heater PCB before](https://github.com/JDolven/Replacing-HF_LPT120A-in-a-millheat-heater/blob/master/images/81401114_2908728079137369_4471008706858844160_n.jpg)