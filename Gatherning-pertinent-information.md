     
# NEED STATEMENT
There is a need of a smart machine which can move on rope and carry some payload.
# INTRODUCTION TO THE PROJECT
Rope walking robot is a type of mobile robot.the path followed by the robot is through a rope,it clutches on the rope through it's limbs and walks throughout the lenght of the rope by carrying some payload.

This robot is playing an important role to transfer the materialistic load from one end to another.it is designed for military application to enable them have surveillance capability,it is adopted for risky areas,during a rescue operation where the robot can be used to transport casualities,to pick and load operation in a factory.
# DIY PROJECT

## ROPE CLIMBING ROBOT

https://i.ytimg.com/an_webp/LDC5t2SaqJ8/mqdefault_6s.webp?du=3000&sqp=CPzA8eIF&rs=AOn4CLDDA8iuuYiLWZzstOTv_zdXgiuXAg



# SOME EXISTING SOLUTIONS TO OUR PROJECT
 
## 1)Piston mechanism based rope walking robot:-

https://youtu.be/t71fKz9pRvA


![capture](https://user-images.githubusercontent.com/47101262/52395228-512ed300-2ad3-11e9-8198-40a9009bba32.PNG)

The piston mechanism consists of crank,connecting rod and end bar.A DC Motor is connected with the crank to rotate it.When the crank is rotated,angular motion of the crank is converted into linear motion of the end bar and input torque from the DC Motor is transformed into linear force on the robot.In order for the linear motion to succeed,the end bar is attached to a slider,.as shown in fig.so that the slidder will guides the end to move in linear direction.then from the hrlp from the two clampers,the linear motion will be used to climb the rope.

components:

1.DC Motors

2.Motor clamps

3.Servo motors

4.Switches,Wires,Screws

5.Thin metal rods

6.Battery

7.Sensors

8.Micro controller PIC16F877A

## 2)The rope car robot:-

https://youtu.be/h0R1OUNKOWg

The car robot consists of a platform which is made with the help of 2 short rectangular plates and L angles. both the plates are added with the help of flexible strips.using the plate make L shape with the help of one L angle and a square plate.Add a motor in the center hole of second row of the square plate.now add a filler and wheel to the motor and lock it with the shaft stopper,make one more L shape as the last was made.now fix both the L shape on the top of the platform and make sure both the wheels are alinged.now add one-one IR sensor on the both sides of platform alinged with the wheel.do wiring and connect the brain to the robot.

## 3)Rope traversing robot:-

https://youtu.be/oWBw3l1KlPL

Rope traversing is meant to make an "AUTONOMOUS ROPE TRAVERSING"bot.In mechanical part we have used "rack and pinion"mechanism for translation of the bot while "Lead screw"as gripping mechanism.They have used high torque DC Motor to serve our purpose.in electronic part we have used arduino,motor drivers and current sensors,to make it an autonomous one so that it can adjust its gripper according to diameter of rope. 

## 4)Rope walker robot:-

https://youtu.be/2_zgnF4lb2Y

The walker robot mechanism is the basic mechanism used in tranferring raw materials,it consists of sensors which works by sensing the hand of the person operating it and stops by sensing the hand itself,it moves continously for about 7 minutes
 
Components:-Rectangular frame,DC Motors,arduino,sensor,wheels.
# COMPONENTS USED
1.Arduino uno:

![figure 1](https://media3.picsearch.com/is?zQZvTijOPqDe9UDGatx3uVygNRvg5F8i2-VZKp_xTIc&height=196)

Arduino is an open source hardware and software company,project and user community that designs and manufactures single board microcontroller kits for building digital devices and interactive objects that can sense and control both physically and digitally.arduino boards designs use a variety of microprocessors and controllers.the boards are equipped with sets of digital and analog input/output(I/O)pins that may be interfaced to various expansion boards or breadboards(shields)and other circuits.the boards feature serial communications interfaces,including Universal Serial Bus(USB)on some models,which are also used for loading programs from personal computers.the microcontrollers are typically programmed using a dialect of features from the programming languages C and C++.In addition to using traditional compiler toolchains,the arduino project provides an integrated development environment(IDE)based on the processing language project.

2. Servo motors:

![figure 2](https://media3.picsearch.com/is?QsqVdpA-A-6-IaLBeD3gVJpTaj6SM7HpqjyJHXPgVPQ&height=269) 

A Servomotor is a rotatory actuator or linear actuator that allows for precise control of angular or linear position,velocity and acceleration.it consists of a suitable motor coupled to a sensor for position feedback.it also requires a relatively sophisticated controller,often a dedicated module designed specifically for use with servomotors.these are not specific class of motor although the term servomotor is often used to refer to a motor suitable for use in a closed loop control system.

3.IR Sensor:

![figure 3](https://media1.picsearch.com/is?stB8MkIw4gsBXl_SWA5M_AXcYnbEFKbY7U0Wzi8Bps0&height=255)

An IR Sensor is an electronic device,that emits in order to sense some aspects of the surroundings.An IR Sensor can measure the heat of an object as well as detects the motion.these types of sensors measure only infrared radiation,rather than emitting it,that is called as a passive IR Sensor.usually in the infrared spectrum,all the objects radiate some form of thermal radiations.these types of radiations are invisibleto our eyes,that can be detected by an infrare sensor.the emitter is simply an IR LED(Light emitting diode) and the detector is simply an IR photodiode which is sensitive to IR Light of same wavelengh as that emitted by the IR LED.when IR light falls on the photodiode,the resistances and these output voltages,change in proportion to the magnitude of the IR light received.

4.DC Motor:

![figure 4](https://media1.picsearch.com/is?vSr1fIIyO6z9bXoqUMyeKuk-O7gisnsPFrT27hhwIMo&height=254)

A DC Motor is any of a class of rotatory electrical machines that converts direct current electrical energy into mechanical energy.the most common types rely on the forces produced by magnetic fields.nearly all types of DC motors have some internal mechanism,either electromagnetic or electronic,to periodically change the direction of current flow in part of the motor.DC Motors were the first type widely used,since they could be powered from existing direct current lighting power distribution systems.A DC Motor's speed can be controlled over a wide range,using either a variable supply voltage or by changing the strength of current in its fields windings.small DC Motors are used in tools,toys and appliances.the universal motor can operate on direct current but is a lightweight brushed motor used for portable power tools and appliances.larger DC Motors are used in propulsion of electric vehicles,elevator and hoists,or in drives for steel rolling mills.the advent of power electronics has made replacement of DC motors with AC motors possible in many applications. 

5.Breadboard:

![figure 5](https://media1.picsearch.com/is?vI2QzUGZhGM92gDM89D8SnIq7vi2ZjS5Y9fimlp5Oik&height=247)

A breadboard is a construction base for prototyping of electronics.originally it was literally a bread board,a polished piece of wood used for slicing bread,the solderless breadboard became available and nowadays the term breadboard is commonly used to refer to these.the solderless breadboard does not require soldering,it is reusable.this makes it easy to use for creating temporary prototypes and experimenting with circuit design.for this reason solderless breadboard are also popular with students and in technological education.older breadboard does not have these kind of property.a stripboard and similar prototyping printed circuit boards,which are used to build semi-permanent soldered prototypes or one-offs,cannot easily be reused.a variety of electronic systems may be prototyped by using breadboards,from small analog and digital circuits to complete central processing units(CPUs).

6.Stepper motor:

![figure 6](https://media3.picsearch.com/is?KCTZvjW_q-cOThO0LGO6R0D7RgVvvJhnw7XCFvoqZt4&height=227)

A stepper motor or step motor or stepping motor is a brushless DC electric motor that divides a full rotation into number of equal steps.the motor's position can then be commanded to move and hold at one these steps without any position sensor for feedback,as long s the motor is carefully sized to the application in respect to torque and speed.switched reluctance motors are very large stepping motors with a reduced pole count,and generally are closed-loop commutated.


7.Battery:

![figure 7](https://media2.picsearch.com/is?3cneRc2YgIQgBHfCsN_ZA7dbv3xFOlJOAl4P6bC9Z4c&height=216)

An electric battery is a device consisting of one or more electrochemical cells with external connections provided to power electrical devices such as flashlights,smartphones and electric cars.when a battery is supplying electric power,its positive terminal is the cathode and its negative terminal is anode.the terminal marked negative is the source of electrons that will flow through an external electric circuit to the positive terminal.when a battery is connected to the external electric load,a redox reaction converts high-energy reactants to lower-energy products,and the free-energy difference is delivered to the external circuit as electrical energy.historically the term battery specifically referred to a device composed of multiples cells,however the usage has evolved to include devices composed of a single cell.

8.Channel relay:

![figure 8](https://media2.picsearch.com/is?j5wFDTNHhS2khsXyoOnwqQTm49Zg2ATUPkhGIXbaWIE&height=341)

A relay is an electrically operated switch.many relays use an electromagnet to mechanically operate a switch,but other operating principles are also used,such as solid-state relays.relays are use where it is necessary to control a circuit by a separate low-power signal,or where several circuits must be controlled by one signal.the first relays were used in long distance telegraph circuits as amplifiers:they repeated the signal coming in from one circuit and retransmitted it on another circuit.relays were used extensively in telephone exchanges and early computers to perform logical operations.

9.Potentiometer:

![figure 9](https://media4.picsearch.com/is?YC1nUK93De90UlPcyUZ9vFMRcOM-2rYKDoxWdbPxvPw&height=240)


A potentiometer is a three terminal resistor with a sliding or rotating contact that forms an adjustable voltage divider,if only two terminals are used,one end and the wiper,it acts as a variable resistor or rheostat.they are commonly used to control electrical devies such as volume controls on audio equipment.potentiometers operated by a mechanism can be used as position transducers,for example in a joystick.potentiometers are rarely used to control significant power,since the power dissipated in the potentiometer would be comparable to the power in the controlled load.


10.Adapter:

![figure 10](https://media1.picsearch.com/is?PAWE3U6Zxtr5egR3PU4UnOgfY7CAszeX-MK20IlK0Qo&height=341)

An adapter is a device that converts attributes of one electrical device or system to those of an otherwise incompatible device or system.some modify power or signal attributes,while others merely adapt the physical form of one electrical connector to another.


11.Resistor box:

![figure 11](https://media5.picsearch.com/is?OV98Mb_j7TgiI3UPyp2f_AX_qp2gET6Aq21LVLIWy18&height=252)

A resistor is a passive two-terminal electrical component that implement electrical resistance as a circuit element.in electronic circuits,resistors are used to reduce current flow,adjust signal levels,to divide voltages,bias active elements,and terminate transmission lies,among other users.high-power resistors that can dissipate many watts of electrical power as heat,may be used as part of motor controls,in power distribution systems,or as test loads for generators.fixed resistors have resistances that only change slightly with temperatures,time or operating voltage.variable resistors can be used to adjust circuit elements,or as sensing devices for heat,light,humidity,force,or chemical activity.

# COST ESTIMATION OF THE COMPONENTS

|Sl.no|Items|Price|
|--|---------|-------|
|1.|IR Sensor|Rs.60/-|
|2.|POT 10K|Rs.8/-|
|3.|Wire stripper|Rs.55/-|
|4.|1/22 Wire packet|Rs.35/-|
|5.|LED 5mm|Rs.20/-|
|6.|SG-90 Servo|Rs.170/-|
|7.|Jumper wire|Rs.60/-|
|8.|7805 IC|Rs.15/-|
|9.|All in one resistor box1/4w|Rs.35/-|
|10.|Arduino uno+cable|Rs.470/-|
|11.|DC Motor|Rs.170/-|
|12.|Breadboard|Rs.90/-|
|13.|2 channel relay|Rs.190|




### references:

https://i.ytimg.com/an_webp/LDC5t2SaqJ8/mqdefault_6s.webp?du=3000&sqp=CPzA8eIF&rs=AOn4CLDDA8iuuYiLWZzstOTv_zdXgiuXAg

https://youtu.be/t71fKz9pRvA (video 1)

https://www.sciencedirect.com/science/article/pii/S1877705812026100 (Piston mechanism)

https://youtu.be/h0R1OUNKOWg (video 2)

https://www.avishkaarbox.com/blogs/how-make-rope-car-robot/ (Robot car mechanism)

https://youtu.be/oWBw3l1KlPL (video 3)

https://youtu.be/2_zgnF4lb2Y (video 4)

https://en.m.wikipedia.org/wiki/arduino_uno

https://en.wikipedia.org/wiki/Servomotor

https://www.elprocus.com/infrared-ir-sensor-circuit-and-working/

https://en.wikipedia.org/wiki/DC_motor

https://en.wikipedia.org/wiki/Breadboard

https://en.wikipedia.org/wiki/Stepper_motor

https://en.wikipedia.org/wiki/Electric_battery

https://en.wikipedia.org/wiki/Relay

https://en.wikipedia.org/wiki/Potentiometer

https://en.wikipedia.org/wiki/Adapter

https://en.wikipedia.org/wiki/Resistor





 
  
