2. Pertinent Gathering Information 

Need Statement
    A design laboratory in Hubli requires a setup to create accurate 3D models of physical objects using photogrammetry. The system should allow the object and its tent to move while keeping the camera fixed in position to maintain consistent image capture quality.

Introduction to Photogrammetry Model

   Photogrammetry is a technique used to obtain reliable information about physical objects and the environment through the process of recording, measuring, and interpreting photographic images. It involves capturing multiple images of an object from different angles and using specialized software to reconstruct a 3D digital model.

In this model, instead of moving the camera around the object, the object and its tent are designed to move while the camera remains stationary. This setup minimizes camera alignment errors and ensures a consistent field of view for high-accuracy modeling.

https://www.sciencedirect.com/topics/earth-and-planetary-sciences/photogrammetry

What is a Photogrammetry Model?

    A photogrammetry model is a system that captures images of a physical object from various angles to generate a 3D digital representation. The model uses software to process overlapping images and construct accurate geometrical and texture details of the object.

Why a Movable Object and Tent with Stationary Camera?

    In traditional photogrammetry setups, the camera moves around a stationary object. However, by keeping the camera fixed and allowing the object and its tent to move:

Consistency is maintained in image capture, as the camera parameters and lighting conditions remain constant.

Reduced calibration errors since the stationary camera eliminates positional shifts and focus inconsistencies.

Ease of automation because object rotation and movement can be motor-controlled for precise angle capture.

Compact setup, making it more suitable for laboratory environments or confined spaces.

This approach improves the repeatability and accuracy of 3D model reconstruction while simplifying the overall Need Statement

<html>
<body>
<!--StartFragment--><h2 data-start="339" data-end="361">Why Photogrammetry?</h2>
<p data-start="363" data-end="823">Photogrammetry plays a vital role in creating accurate and detailed 3D representations of real-world objects.<br data-start="472" data-end="475">
It is used widely in engineering, architecture, archaeology, and digital modeling because it enables <strong data-start="576" data-end="600">precise measurements</strong>, <strong data-start="602" data-end="624">realistic textures</strong>, and <strong data-start="630" data-end="654">non-contact scanning</strong> of objects.<br data-start="666" data-end="669">
Using a stationary camera with a <strong data-start="702" data-end="729">movable object and tent</strong> improves consistency in lighting and focus, resulting in <strong data-start="787" data-end="822">high-quality 3D reconstructions</strong>.</p>
<hr data-start="825" data-end="828">
<h3 data-start="830" data-end="858">Example Images / Actions</h3>
<p data-start="859" data-end="1041">image ---------------&gt; OBJECT ROTATION<br data-start="897" data-end="900">
image ---------------&gt; OBJECT TILT<br data-start="934" data-end="937">
image -------------------&gt; OBJECT MOVEMENT INSIDE TENT<br data-start="991" data-end="994">
image ---------------------&gt; LIGHT ADJUSTMENT</p>
<hr data-start="1043" data-end="1046">
<h2 data-start="1048" data-end="1071">Photogrammetry Model</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Sl. No | Components Used | Principle | Function | Links
-- | -- | -- | -- | --
1. | Stepper Motor | Stepper motors move in discrete steps based on electrical pulses. Each pulse rotates the shaft a fixed angle, allowing for precise control of object positioning. | Used to rotate or tilt the object and tent for capturing multiple angles. | Stepper Motor Working
2. | Servo Motor | A servo motor works as part of a closed-loop control system that provides precise angular positioning using feedback mechanisms. | Used to finely adjust the object’s tilt and angle relative to the camera for accurate frame capture. | How Servo Motors Work
3. | Arduino | Arduino is a microcontroller board that allows easy programming and integration of various sensors and actuators. | Controls motors and synchronizes their movements with the camera trigger. | Arduino Basics
4. | Breadboard | Breadboards use metal clips arranged in rows and columns to interconnect components without soldering. | Allows for temporary and organized wiring between Arduino, motors, and sensors. | Breadboard Usage
5. | Camera (Fixed Position) | The stationary camera captures multiple images as the object moves within the tent. Consistent focus and calibration ensure accurate modeling. | Used for capturing sequential images of the object for 3D reconstruction. | Photogrammetry Basics
6. | Object Tent | The tent diffuses light evenly and minimizes reflections and shadows. | Ensures consistent lighting conditions for high-quality image capture. | Lighting for Photogrammetry
7. | Cables | Conduct electricity and transmit control signals between components. | Used to connect power, sensors, and communication lines between Arduino and motor drivers. | —

</div></div><!--EndFragment-->
</body>
</html>Why Photogrammetry?

Photogrammetry plays a vital role in creating accurate and detailed 3D representations of real-world objects.
It is used widely in engineering, architecture, archaeology, and digital modeling because it enables precise measurements, realistic textures, and non-contact scanning of objects.
Using a stationary camera with a movable object and tent improves consistency in lighting and focus, resulting in high-quality 3D reconstructions.

Example Images / Actions

image ---------------> OBJECT ROTATION
image ---------------> OBJECT TILT
image -------------------> OBJECT MOVEMENT INSIDE TENT
image ---------------------> LIGHT ADJUSTMENT


| **Sl. No** | **Components Used** | **Principle** | **Function** | **Links** |
|:-----------:|:-------------------|:--------------|:--------------|:-----------|
| **1.** | **Stepper Motor** | Stepper motors move in discrete steps based on electrical pulses. Each pulse rotates the shaft a fixed angle, allowing for precise control of object positioning. | Used to rotate or tilt the object and tent for capturing multiple angles. | [Stepper Motor Working](https://www.fujielectric.com/products/column/servo/servo_01.html) |
| **2.** | **Servo Motor** | A servo motor works as part of a closed-loop control system that provides precise angular positioning using feedback mechanisms. | Used to finely adjust the object’s tilt and angle relative to the camera for accurate frame capture. | [How Servo Motors Work](https://www.kollmorgen.com/en-us/blogs/_blog-in-motion/articles/how-servo-motors-work/) |
| **3.** | **Arduino** | Arduino is a microcontroller board that allows easy programming and integration of various sensors and actuators. | Controls motors and synchronizes their movements with the camera trigger. | [Arduino Basics](https://blog.miguelgrinberg.com/post/building-an-arduino-robot-part-i-hardware-components) |
| **4.** | **Breadboard** | Breadboards use metal clips arranged in rows and columns to interconnect components without soldering. | Allows for temporary and organized wiring between Arduino, motors, and sensors. | [Breadboard Usage](https://blog.miguelgrinberg.com/post/building-an-arduino-robot-part-i-hardware-components) |
| **5.** | **Camera (Fixed)** | The stationary camera captures sequential images as the object moves within the tent, ensuring consistent framing and focus. | Used for capturing sequential images of the object for 3D reconstruction. | [Photogrammetry Basics](https://www.sciencedirect.com/topics/earth-and-planetary-sciences/photogrammetry) |
| **6.** | **Object Tent** | The tent diffuses light evenly and prevents reflections or shadows from affecting the captured images. | Provides consistent illumination conditions for accurate photogrammetric capture. | [Lighting for Photogrammetry](https://www.photogrammetry.com/articles/lighting-tips) |