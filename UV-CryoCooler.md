The UV CryoCooler consists of an of the shelf compressor based portable cooler boxes, modified with custom electronics. The electronics are design to be manufactured as a single board but can be snapped into two boards; the controller PCB and the LED panel PCB. The two panels can then be connected together with an A to A, 60 pin,  FPC cable thus keeping as much of the heat producing electronics on the outside of cooler box. 

<img width="302" height="198" alt="alpicool" src="https://github.com/user-attachments/assets/6e3f12ad-046c-4f68-bed9-fefb0f60b56e" />
<img width="244" height="198" alt="philips" src="https://github.com/user-attachments/assets/84e4977b-7ff2-4d1e-a739-caadaf1861b1" />


Two cooler boxes have been tested; An Alpicool C9 and a Philips TB5301. They both performed similarly with the Philips reaching -20 faster. The cooler boxes need to be slightly modified to allow for the mounting of the LED panel.  

The Printed Circuit Board (PCB) design files can be found in [documentation](https://github.com/FrancisCrickInstitute/VP-CLEM-KIT/tree/main/documentation)

A first version of the board was designed for testing the premises (light intensity, temperatures, curing times) while a second version was designed to address findings from the first. In particular it addresses:
* on board modulation of the LED intensity
* smaller (in dimensions) LED panel with more a dense LED pattern
* on board 3 point temperature monitoring
* Safety features: Thermal fuses, UV interlock an smart control
<img width="2238" height="1402" alt="v1" src="https://github.com/user-attachments/assets/c134c37c-9260-4754-9f62-9d3e742b1845" />
<img width="688" height="1314" alt="v2" src="https://github.com/user-attachments/assets/b7ec7990-14fa-4593-9904-1b599c72e5a7" />
