# **PITN Master Robotics Parts & Components Taxonomy**

**POWER IN THE NUMBERS (PITN)**  
Author: Aaron Bailot (ROBOPARTS.ai) 
**Physical Robotics Components, Parts, Assemblies and BOM**  
**Classification**  
**Document type:** Taxonomy and controlled-vocabulary framework  
**Status:** Working classification proposal  
**Scope:** Physical robotics hardware only

---

## **1\. Purpose**

The PITN Master Robotics Parts & Components Taxonomy establishes a  
structured vocabulary for identifying, classifying and connecting  
physical components used in robotics manufacturing.

The taxonomy is organized around PITN's 36 existing component  
namespaces. Each namespace serves as a category-specific identity entry  
point. Terms beneath each namespace describe component families, types,  
subtypes and commonly used BOM descriptions.

The framework is intended to support:

* Component and replacement-part identification.  
* Engineering and manufacturing bills of materials (BOMs).  
* Manufacturer part number (MPN), internal SKU and supplier  
  cross-reference.  
* Component discovery and procurement searches.  
* Parent-child assembly relationships.  
* Revision, serial-number and lot traceability.  
* Technical-document association.  
* Compatibility research and lifecycle records.  
* Consistent terminology across engineering, procurement,  
  manufacturing, service and recovery workflows.

**Foundational principle: CONNECT THE PHYSICAL COMPONENT TO THE**  
**INFORMATION THAT ALREADY DESCRIBES IT.**

## **2\. Scope and terminology policy**

This document covers physical robotics hardware, including:

1. Individual components and parts.  
2. Mechanical, electrical and electronic components.  
3. Sensors and measurement devices.  
4. Actuation, transmission and motion components.  
5. End-effectors, tooling and exchange equipment.  
6. Physical assemblies, modules and subassemblies.  
7. Structural components and robot subsystems.  
8. Replacement parts and serviceable items.

Software, firmware, AI models, digital capabilities, tasks, applications  
and non-physical services are outside this taxonomy.

### **2.1 Preferred terminology**

Each classification should have one preferred name. Alternative names,  
abbreviations, commercial descriptions and manufacturer-specific  
expressions should be stored as synonyms or search terms rather than  
treated as separate component classes without justification.

### **2.2 Classification distinctions**

The following distinctions should be maintained:

* **Component family:** A broad class of related physical items.  
* **Component type:** A recognizable kind of component within a  
  family.  
* **Component subtype:** A more specific technical or constructional  
  variation.  
* **Assembly:** Two or more parts combined into an identifiable  
  functional or structural unit.  
* **BOM description:** The concise description used to identify an  
  item at a particular BOM position.  
* **Manufacturer designation:** The manufacturer's own product name,  
  part number or catalog description.

A namespace is a PITN classification and identity entry point. It does  
not, by itself, establish that every term beneath it is a formally  
standardized term, a certification, a technical approval or a  
manufacturer designation.

### **2.3 Namespace assignment**

Assign a component to the namespace that best describes its primary  
physical identity and function. Where a product combines several  
functions, classify the complete product by its principal identity and  
represent its constituent parts through separate BOM relationships when  
those parts are individually identifiable.

Do not create duplicate component identities merely because the same  
item is used in different robot assemblies.

## **3\. Taxonomy structure**

PITN recommends the following classification hierarchy:

---

Level Classification Example

---

1 Namespace / component `.actuator`  
family

2 Component type Rotary actuator

3 Component subtype Electric rotary  
actuator

4 Technical attributes Torque, speed, voltage,  
dimensions, interface

## **5 Manufacturer-identifiable Manufacturer, MPN,**

## **item revision, SKU, serial**

## **or lot**

The namespace identifies the classification destination. The taxonomy  
identifies the kind of component. Technical attributes describe its  
characteristics. Manufacturer and lifecycle identifiers distinguish the  
actual item or production instance.

## **4\. Existing 36-namespace taxonomy**

The following lists are proposed controlled vocabulary entries. They are  
not assertions that every listed expression has a single universal  
definition or is used identically by every manufacturer. Terminology  
should be validated against engineering usage, supplier catalogs and  
applicable technical documentation before being designated as a  
preferred term.

### **A. Motion, articulation and mechanical transmission**

#### **01\. `.actuator` \--- Actuator**

**Purpose:** Identify physical devices and assemblies that produce or  
control mechanical motion.

**Component types and subtypes:**

* Electric actuator  
* Hydraulic actuator  
* Pneumatic actuator  
* Rotary actuator  
* Linear actuator  
* Servo actuator  
* Direct-drive actuator  
* Integrated actuator  
* Electromechanical actuator  
* Voice-coil actuator  
* Piezoelectric actuator  
* Actuator assembly  
* Actuator module  
* Actuator housing  
* Actuator shaft  
* Actuator mounting bracket  
* Actuator coupling  
* Actuator bearing  
* Actuator brake  
* Actuator feedback device

**Classification note:** Distinguish a complete actuator assembly from  
separately identifiable motors, reducers, brakes, encoders and drive  
electronics.

#### **02\. `.reducer` \--- Mechanical Reducer**

**Purpose:** Identify gear reduction devices and mechanical transmission  
assemblies.

* Gear reducer  
* Speed reducer  
* Planetary gear reducer  
* Strain-wave gear reducer  
* Harmonic-drive gear  
* Cycloidal gear reducer  
* Bevel gear reducer  
* Spur gear reducer  
* Helical gear reducer  
* Worm gear reducer  
* Hypoid gear reducer  
* Gearbox  
* Gear train  
* Reduction gear assembly  
* Gear set  
* Sun gear  
* Planet gear  
* Ring gear  
* Output shaft  
* Input shaft  
* Gear housing  
* Gear carrier  
* Flexible spline  
* Circular spline  
* Cross-roller bearing assembly

**Classification note:** A reducer, gearbox and complete transmission  
assembly should not automatically be treated as interchangeable  
descriptions.

#### **03\. `.roboticjoint` \--- Robotic Joint**

**Purpose:** Identify joints and identifiable joint assemblies within a  
robot's mechanical structure.

* Rotary joint  
* Prismatic joint  
* Revolute joint  
* Sliding joint  
* Universal joint  
* Spherical joint  
* Helical joint  
* Cylindrical joint  
* Planar joint  
* Active joint  
* Passive joint  
* Powered joint  
* Unpowered joint  
* Joint assembly  
* Joint module  
* Joint housing  
* Joint shaft  
* Joint bearing  
* Joint coupling  
* Joint brake  
* Joint lubrication system  
* Integrated robotic joint

#### **04\. `.kinematiclink` \--- Kinematic Link**

**Purpose:** Identify structural links connecting joints within a  
robot's kinematic structure.

* Robotic link  
* Structural link  
* Connecting link  
* Rigid link  
* Kinematic link  
* Link assembly  
* Link housing  
* Link bracket  
* Link connector  
* Link mounting interface  
* Upper-arm link  
* Forearm link  
* Leg link  
* Parallel link  
* Coupling link

#### **05\. `.encoder` \--- Encoder**

**Purpose:** Identify devices that encode position, displacement,  
rotation or motion information.

* Rotary encoder  
* Linear encoder  
* Absolute encoder  
* Incremental encoder  
* Magnetic encoder  
* Optical encoder  
* Inductive encoder  
* Capacitive encoder  
* Multiturn encoder  
* Single-turn encoder  
* Shaft encoder  
* Hollow-shaft encoder  
* Encoder assembly  
* Encoder module  
* Encoder disc  
* Encoder ring  
* Encoder readhead  
* Encoder sensor  
* Encoder interface

#### **06\. `.rollingbearing` \--- Rolling Bearing**

**Purpose:** Identify rolling-element bearings and their identifiable  
components.

* Ball bearing  
* Deep-groove ball bearing  
* Angular-contact ball bearing  
* Thrust ball bearing  
* Roller bearing  
* Cylindrical roller bearing  
* Tapered roller bearing  
* Spherical roller bearing  
* Needle roller bearing  
* Crossed-roller bearing  
* Thin-section bearing  
* Four-point-contact bearing  
* Self-aligning bearing  
* Bearing assembly  
* Bearing housing  
* Bearing race  
* Inner ring  
* Outer ring  
* Rolling element  
* Bearing cage  
* Bearing seal

#### **07\. `.mechanicalinterface` \--- Mechanical Interface**

**Purpose:** Identify physical mounting, connection, alignment and  
coupling interfaces.

* Robot mounting interface  
* Tool mounting interface  
* Base mounting surface  
* End-effector mounting interface  
* Mounting flange  
* Robot flange  
* Adapter flange  
* Mechanical coupling  
* Shaft coupling  
* Flexible coupling  
* Rigid coupling  
* Mounting adapter  
* Interface plate  
* Mounting bracket  
* Alignment pin  
* Locating pin  
* Dowel pin  
* Mounting spacer  
* Mechanical connector  
* Flange adapter  
* Linear guide  
* Linear rail  
* Linear bearing  
* Ball screw  
* Lead screw  
* Screw nut  
* Linear slide  
* Guide carriage  
* Guide block  
* Guide shaft

#### **08\. `.fastener` \--- Fastener**

**Purpose:** Identify fastening products and fastening components used  
in robot assemblies.

* Bolt  
* Screw  
* Machine screw  
* Socket-head cap screw  
* Set screw  
* Shoulder screw  
* Stud  
* Nut  
* Hex nut  
* Lock nut  
* Washer  
* Spring washer  
* Retaining ring  
* Circlip  
* Cotter pin  
* Clevis pin  
* Dowel pin  
* Threaded insert  
* Rivet  
* Blind rivet  
* Threaded rod  
* Locking fastener  
* Fastener assembly

### **B. End-effectors, tooling and robot structures**

#### **09\. `.endeffector` \--- End Effector**

**Purpose:** Identify physical devices attached to a robot's mechanical  
interface to perform an operation or interact with an object or  
environment.

* Gripper  
* Mechanical gripper  
* Electric gripper  
* Pneumatic gripper  
* Hydraulic gripper  
* Parallel gripper  
* Angular gripper  
* Three-jaw gripper  
* Two-jaw gripper  
* Adaptive gripper  
* Robotic hand  
* Multifingered hand  
* Suction gripper  
* Vacuum gripper  
* Magnetic gripper  
* Soft gripper  
* Finger gripper  
* Internal gripper  
* External gripper  
* Welding gun  
* Spray gun  
* Dispensing tool  
* Screwdriving tool  
* Drilling tool  
* Cutting tool  
* Polishing tool  
* Deburring tool  
* Grinding tool  
* Assembly tool  
* Material-handling tool  
* Tooling assembly  
* End-effector adapter

**Classification note:** A gripper is one type of end-effector. The two  
terms should not be treated as synonyms for all applications.

#### **10\. `.toolchanger` \--- Tool Changer**

**Purpose:** Identify physical mechanisms and associated hardware used  
to exchange tools or end-effectors.

* Automatic tool changer  
* Robotic tool changer  
* Quick-change device  
* Tool coupling  
* Robot-mounted part  
* Tool-mounted part  
* Master plate  
* Tool plate  
* Locking mechanism  
* Release mechanism  
* Tool changer adapter  
* Tool docking station  
* Tool storage station  
* Automatic coupling  
* Pneumatic tool coupling  
* Electrical tool coupling  
* Fluid coupling  
* Multi-connection coupling

#### **11\. `.robotframe` \--- Structural Frame**

**Purpose:** Identify the chassis, structural members, housings and  
load-bearing structures of robotic equipment.

* Robot frame  
* Chassis  
* Main frame  
* Structural frame  
* Base frame  
* Support frame  
* Load-bearing frame  
* Frame assembly  
* Frame member  
* Crossmember  
* Structural bracket  
* Mounting plate  
* Support plate  
* Reinforcement plate  
* Housing  
* Enclosure  
* Structural panel  
* Cover plate  
* Access panel  
* Protective guard

#### **12\. `.roboticarm` \--- Robotic Arm**

**Purpose:** Identify robotic arm assemblies and their identifiable  
structural subassemblies.

* Robot arm  
* Manipulator arm  
* Arm assembly  
* Upper arm  
* Forearm  
* Shoulder assembly  
* Elbow assembly  
* Arm link  
* Arm housing  
* Arm mounting bracket  
* Arm support  
* Arm cover  
* Arm cable guide  
* Arm structural member

#### **13\. `.roboticwrist` \--- Robotic Wrist**

**Purpose:** Identify wrist assemblies that position and orient an  
end-effector.

* Wrist assembly  
* Wrist joint  
* Wrist housing  
* Wrist actuator  
* Wrist reducer  
* Wrist bearing  
* Wrist flange  
* Wrist coupling  
* Wrist shaft  
* Wrist mounting interface

#### **14\. `.roboticleg` \--- Robotic Leg**

**Purpose:** Identify leg assemblies and their physical mechanical  
components.

* Leg assembly  
* Hip joint  
* Hip actuator  
* Thigh link  
* Knee joint  
* Knee actuator  
* Lower-leg link  
* Ankle joint  
* Ankle actuator  
* Foot assembly  
* Leg frame  
* Leg bearing  
* Leg transmission  
* Leg structural link

#### **15\. `.robotichand` \--- Robotic Hand**

**Purpose:** Identify complete robotic hand assemblies and their  
identifiable constituent parts.

* Robotic hand assembly  
* Multifingered robotic hand  
* Underactuated hand  
* Anthropomorphic hand  
* Adaptive hand  
* Finger assembly  
* Finger link  
* Finger joint  
* Finger actuator  
* Finger tendon  
* Finger mechanism  
* Thumb assembly  
* Palm assembly  
* Hand housing  
* Fingertip  
* Tactile fingertip  
* Finger pad  
* Hand transmission

#### **16\. `.robotsystem` \--- Robot System**

**Purpose:** Identify a complete robot system or defined top-level robot  
configuration.

* Robot assembly  
* Robot platform  
* Robot manipulator  
* Mobile robot platform  
* Humanoid robot assembly  
* Robot base  
* Robot subsystem  
* Robot module  
* Robot subassembly  
* Robot mounting assembly

**Classification note:** Use this namespace for the top-level system  
identity. Individual parts and subassemblies should retain their own  
component classifications and identities.

### **C. Sensors, perception and measurement**

#### **17\. `.robotsensor` \--- Robot Sensor**

**Purpose:** Identify individual sensing devices used throughout robotic  
equipment.

* Proximity sensor  
* Position sensor  
* Displacement sensor  
* Distance sensor  
* Pressure sensor  
* Temperature sensor  
* Humidity sensor  
* Inertial sensor  
* Motion sensor  
* Acceleration sensor  
* Angular-velocity sensor  
* Vibration sensor  
* Contact sensor  
* Tactile sensor  
* Touch sensor  
* Limit sensor  
* Speed sensor  
* Level sensor  
* Current sensor  
* Voltage sensor  
* Magnetic sensor  
* Ultrasonic sensor  
* Inductive sensor  
* Capacitive sensor  
* Hall-effect sensor

#### **18\. `.sensingmodule` \--- Sensing Module**

**Purpose:** Identify integrated sensing assemblies containing one or  
more sensing devices or functions.

* Sensor module  
* Inertial measurement unit (IMU)  
* Sensor array  
* Multisensor module  
* Sensor fusion module  
* Environmental sensing module  
* Motion sensing module  
* Position sensing module  
* Tactile sensing module  
* Contact sensing module  
* Proximity sensing module  
* Integrated sensor assembly  
* Sensor interface module  
* Sensor electronics assembly

#### **19\. `.torquesensor` \--- Torque Sensor**

* Torque sensor  
* Rotary torque sensor  
* Static torque sensor  
* Dynamic torque sensor  
* Inline torque sensor  
* Reaction torque sensor  
* Shaft torque transducer  
* Torque measurement assembly  
* Torque sensing element

#### **20\. `.forcesensor` \--- Force Sensor**

* Force sensor  
* Compression force sensor  
* Tension force sensor  
* Load cell  
* Strain-gauge force sensor  
* Single-axis force sensor  
* Multiaxis force sensor  
* Force transducer  
* Load measurement assembly  
* Force sensing element

#### **21\. `.forcetorque` \--- Force/Torque Sensor**

* Force/torque sensor  
* Six-axis force/torque sensor  
* Six-degree-of-freedom force/torque sensor  
* Multiaxis force/torque transducer  
* Wrist force/torque sensor  
* Flange-mounted force/torque sensor  
* Force/torque measurement assembly  
* Force/torque sensing module

#### **22\. `.safetysensor` \--- Safety Sensor**

* Safety laser scanner  
* Safety light curtain  
* Safety light barrier  
* Safety proximity sensor  
* Safety position sensor  
* Safety interlock sensor  
* Safety door switch  
* Emergency-stop device  
* Safety-rated presence sensor  
* Pressure-sensitive safety mat  
* Safety edge sensor  
* Protective-field sensor

**Classification note:** A safety-related designation must be supported  
by the relevant product documentation and evidence. A component name  
alone does not establish a safety rating or certification.

#### **23\. `.visionmodule` \--- Vision Module**

* Vision system  
* Machine vision system  
* 2D vision system  
* 3D vision system  
* Stereo vision system  
* Depth sensing module  
* Structured-light module  
* Time-of-flight module  
* Vision processing module  
* Vision controller  
* Vision illumination module  
* Vision inspection module  
* Vision sensor assembly  
* Integrated vision assembly

#### **24\. `.visionsensor` \--- Vision Sensor**

* Image sensor  
* CMOS image sensor  
* CCD image sensor  
* Depth sensor  
* Stereo vision sensor  
* Time-of-flight sensor  
* Infrared sensor  
* Thermal imaging sensor  
* Optical sensor  
* Laser displacement sensor  
* Optical distance sensor  
* Line-scan sensor  
* Event-based vision sensor

#### **25\. `.cameramodule` \--- Camera Module**

* Camera module  
* Industrial camera  
* RGB camera  
* Monochrome camera  
* Stereo camera  
* Depth camera  
* Time-of-flight camera  
* Infrared camera  
* Thermal camera  
* 3D camera  
* Global-shutter camera  
* Rolling-shutter camera  
* Camera lens  
* Camera housing  
* Camera mounting bracket  
* Camera interface board  
* Camera cable assembly

### **D. Control, safety, electrical and power**

#### **26\. `.controlsystem` \--- Control System**

* Robot control system  
* Motion control system  
* Servo control system  
* Distributed control system  
* Motion control module  
* Control electronics assembly  
* Control interface module  
* Control signal module  
* Input/output module  
* Digital input module  
* Digital output module  
* Analog input module  
* Analog output module  
* Communication interface module  
* Control backplane

#### **27\. `.robotcontroller` \--- Robot Controller**

* Robot controller  
* Motion controller  
* Servo controller  
* Motor controller  
* Joint controller  
* Embedded controller  
* Industrial controller  
* Programmable logic controller (PLC)  
* Real-time controller  
* Robot control unit  
* Controller board  
* Controller module  
* Controller enclosure  
* Teach pendant  
* Operator control panel  
* Input/output controller  
* Communication controller

#### **28\. `.safetycontroller` \--- Safety Controller**

* Safety controller  
* Safety PLC  
* Safety relay  
* Safety control module  
* Safety input module  
* Safety output module  
* Safety logic controller  
* Emergency-stop controller  
* Safe-motion controller  
* Safety monitoring module  
* Safety interlock controller  
* Safety communication module

#### **29\. `.batterymodule` \--- Battery Module**

* Battery module  
* Battery pack  
* Battery assembly  
* Battery system  
* Rechargeable battery  
* Lithium-ion battery pack  
* Battery management system (BMS)  
* Battery protection module  
* Battery monitoring module  
* Battery enclosure  
* Battery terminal  
* Battery connector  
* Battery cooling plate  
* Battery mounting bracket  
* Battery contactor  
* Battery disconnect unit

#### **30\. `.batterycell` \--- Battery Cell**

* Lithium-ion cell  
* Lithium iron phosphate cell  
* Cylindrical cell  
* Prismatic cell  
* Pouch cell  
* Rechargeable cell  
* Primary cell  
* Cell electrode  
* Cell terminal  
* Cell casing  
* Cell separator  
* Cell interconnect  
* Cell monitoring interface

#### **31\. `.powerconverter` \--- Power Converter**

* Power converter  
* DC-DC converter  
* AC-DC converter  
* DC-AC inverter  
* DC-AC converter  
* AC-AC converter  
* Voltage converter  
* Isolated DC-DC converter  
* Non-isolated DC-DC converter  
* Buck converter  
* Boost converter  
* Buck-boost converter  
* Motor drive  
* Servo drive  
* Variable-frequency drive  
* Power supply unit  
* Switching power supply  
* Power module  
* Inverter module  
* Power semiconductor module

#### **32\. `.powerdistribution` \--- Power Distribution**

* Power distribution unit  
* Power distribution module  
* Power distribution board  
* Electrical distribution panel  
* Busbar  
* Power bus  
* DC bus  
* Power rail  
* Circuit protection device  
* Fuse  
* Circuit breaker  
* Contactor  
* Power relay  
* Distribution terminal block  
* Power junction box  
* Power connection assembly  
* Grounding terminal  
* Electrical grounding assembly

#### **33\. `.circuitboard` \--- Circuit Board**

* Printed circuit board (PCB)  
* Rigid PCB  
* Flexible PCB  
* Rigid-flex PCB  
* Multilayer PCB  
* Single-sided PCB  
* Double-sided PCB  
* PCB assembly (PCBA)  
* Control board  
* Motor driver board  
* Sensor interface board  
* Power management board  
* Communication board  
* Processor board  
* Embedded computing board  
* Interface board  
* Backplane board  
* PCB substrate  
* PCB connector  
* PCB mounting hardware

#### **34\. `.electricalconnector` \--- Electrical Connector**

* Electrical connector  
* Power connector  
* Signal connector  
* Circular connector  
* Rectangular connector  
* Board-to-board connector  
* Wire-to-board connector  
* Wire-to-wire connector  
* PCB connector  
* Coaxial connector  
* Industrial connector  
* High-voltage connector  
* Low-voltage connector  
* Data connector  
* Fiber-optic connector  
* Connector plug  
* Connector receptacle  
* Connector housing  
* Connector contact  
* Connector terminal  
* Connector insert  
* Connector backshell

#### **35\. `.cableharness` \--- Cable Harness**

* Cable assembly  
* Cable harness  
* Wiring harness  
* Electrical harness  
* Power cable  
* Signal cable  
* Communication cable  
* Motor cable  
* Encoder cable  
* Sensor cable  
* Flexible cable  
* Drag-chain cable  
* Robotic cable  
* Shielded cable  
* Coaxial cable  
* Fiber-optic cable  
* Ribbon cable  
* Cable conduit  
* Cable gland  
* Cable termination  
* Cable connector  
* Cable protection sleeve  
* Cable carrier  
* Cable management assembly

#### **36\. `.coolingmodule` \--- Cooling Module**

* Cooling module  
* Cooling assembly  
* Liquid cooling system  
* Air cooling system  
* Cooling fan  
* Axial fan  
* Centrifugal fan  
* Heat sink  
* Heat exchanger  
* Cold plate  
* Liquid cooling plate  
* Cooling pump  
* Coolant reservoir  
* Coolant manifold  
* Radiator  
* Thermal interface material  
* Heat pipe  
* Vapor chamber  
* Cooling duct  
* Thermal management assembly

## **5\. Additional component families to evaluate**

The following families are important to robotics manufacturing and  
should be explicitly represented in the controlled vocabulary. They may  
remain subordinate to an existing namespace or become separate PITN  
namespaces if their independent identity, catalog coverage and BOM use  
justify it.

---

Candidate namespace Preferred category name Initial parent  
classification

---

`.motor` Electric Motor `.actuator`

`.brake` Mechanical Brake `.actuator`

`.gearbox` Gearbox `.reducer`

`.coupling` Mechanical Coupling `.mechanicalinterface`

`.linearguide` Linear Guide `.mechanicalinterface`

`.ballscrew` Ball Screw `.mechanicalinterface`

`.spring` Spring `.roboticjoint`

`.damper` Damper `.roboticjoint`

`.valve` Valve `.actuator`

`.solenoid` Solenoid `.actuator`

`.loadcell` Load Cell `.forcesensor`

## **`.powersupply` Power Supply `.powerconverter`**

### **5.1 Highest-priority candidates**

1. **`.motor`** \--- Electric motors are independently identifiable,  
   sourced and specified components in robotics BOMs.  
2. **`.brake`** \--- Brakes are important for holding, stopping and  
   securing motion assemblies.  
3. **`.gearbox`** \--- Gearboxes have substantial independent  
   manufacturer catalog and replacement-part relevance.  
4. **`.coupling`** \--- Mechanical couplings connect shafts and  
   transmission elements across many robotic assemblies.  
5. **`.linearguide`** \--- Linear guides, rails and carriages are  
   identifiable motion-system components with distinct procurement  
   requirements.

A separate namespace should be approved only when it provides a  
meaningful classification and identity benefit. A new name should not be  
created solely to increase the namespace count.

## **6\. Cross-category missing component checklist**

The following additional terms deserve particular attention during  
taxonomy validation.

---

Component Proposed classification

---

Electric motor `.actuator` / candidate `.motor`

Servo motor `.actuator` / candidate `.motor`

Motor drive `.powerconverter`

Mechanical brake `.actuator` / candidate `.brake`

Gearbox `.reducer` / candidate `.gearbox`

Linear guide `.mechanicalinterface` / candidate  
`.linearguide`

Ball screw `.mechanicalinterface` / candidate  
`.ballscrew`

Lead screw `.mechanicalinterface`

Shaft `.actuator` or `.reducer`,  
according to its role

Mechanical coupling `.mechanicalinterface` / candidate  
`.coupling`

Spring `.roboticjoint` / candidate  
`.spring`

Damper `.roboticjoint` / candidate  
`.damper`

Seal Parent component classification,  
according to its application

Lubrication system `.roboticjoint` or `.reducer`,  
according to its application

Pneumatic valve `.actuator` / candidate `.valve`

Hydraulic valve `.actuator` / candidate `.valve`

Solenoid `.actuator` / candidate `.solenoid`

Load cell `.forcesensor` / candidate  
`.loadcell`

Inertial measurement unit `.sensingmodule`

Tactile sensor array `.sensingmodule`

Foot pressure sensor `.forcesensor`

Battery management system `.batterymodule`

Power supply `.powerconverter` / candidate  
`.powersupply`

Terminal block `.electricalconnector`

## **Electrical enclosure `.robotframe`**

## **7\. BOM classification and identity relationships**

The taxonomy is intended to connect a component's classification with  
its actual position and identity in a manufacturer's BOM.

### **7.1 Illustrative assembly structure**

**Humanoid shoulder joint assembly**

BOM item Physical component Namespace

---

1 Shoulder joint assembly `.roboticjoint`  
2 Electric rotary servo actuator `.actuator`  
3 Harmonic-drive gear `.reducer`  
4 Absolute rotary encoder `.encoder`  
5 Crossed-roller bearing `.rollingbearing`  
6 Mechanical coupling `.mechanicalinterface`  
7 Socket-head cap screw `.fastener`  
8 Electrical cable assembly `.cableharness`

Each BOM item may receive its own persistent PITN identity where the  
item is separately identifiable.

### **7.2 Recommended component record**

Field Purpose

---

PITN component identity Persistent PITN reference  
Namespace Primary component classification  
Preferred component name Controlled terminology  
Component type Specific component category  
Component subtype Further technical classification  
Manufacturer Original manufacturer  
Manufacturer part number Manufacturer's product identifier  
Manufacturer revision Manufacturer's revision designation  
Internal SKU Manufacturer or participant internal identifier  
Supplier Procurement source  
Serial number Individual serialized item  
Lot or batch number Production grouping  
Parent assembly Associated higher-level assembly  
BOM position Position within the relevant BOM  
Quantity Required item quantity  
Unit of measure BOM quantity unit  
Technical attributes Dimensions, ratings and specifications  
Documentation Datasheets, drawings and manuals  
Verification evidence Supporting technical records  
Lifecycle status Active, obsolete, replaced, repaired or recovered

### **7.3 Parent-child relationships**

A component may appear in multiple assemblies and multiple BOM  
configurations. The identity of the component should remain distinct  
from its use in a particular assembly.

PITN should therefore distinguish:

* The identity of the physical component.  
* The manufacturer's product record.  
* The specific serialized or lot-controlled instance.  
* The BOM occurrence.  
* The parent assembly.  
* The applicable revision and configuration.

## **8\. Terminology governance**

To maintain a reliable controlled vocabulary, each proposed term should  
pass the following review criteria.

---

Review criterion Required assessment

---

Technical validity Is the term used accurately in  
engineering?

Manufacturer usage Does it appear in actual  
manufacturer documentation or  
catalogs?

BOM relevance Can it identify a physical BOM item  
or assembly?

Procurement relevance Is it useful for sourcing and  
replacement-part discovery?

Classification clarity Is it distinguishable from  
neighboring categories?

Synonym control Are alternative names and  
abbreviations recorded?

Parent relationship Is its classification destination  
appropriate?

Identity suitability Can an actual component record be  
connected to it?

Documentation Can the classification be supported  
by technical evidence?

## **Duplicate prevention Does an equivalent classification**

## **already exist?**

### **8.1 Preferred-name policy**

Each classification should have one preferred name and may have multiple  
synonyms.

For example:

Preferred name Synonyms / search expressions

---

Electric rotary actuator Rotary electric actuator  
Gear reducer Speed reducer  
Printed circuit board PCB  
Cable harness Wiring harness  
Force/torque sensor F/T sensor  
Ball bearing Radial ball bearing, where applicable

Synonyms should not erase meaningful technical distinctions. Terms  
should be merged only after checking their definitions, physical  
construction and intended application.

### **8.2 Classification status**

Each term should receive one of the following statuses:

* **Proposed:** Identified for inclusion.  
* **Under review:** Awaiting technical or usage validation.  
* **Approved:** Accepted into the controlled vocabulary.  
* **Deprecated:** Retained for historical lookup but no longer  
  preferred.  
* **Redirected:** Mapped to another preferred classification.

## **9\. Implementation priorities**

The recommended expansion sequence is:

---

Phase Scope Deliverable

---

1 Motion, articulation Validated vocabulary  
and transmission for the mechanical core

2 End-effectors, tooling Interaction and  
and structural mechanical assembly  
assemblies vocabulary

3 Sensors, perception and Sensing and feedback  
measurement vocabulary

4 Control, safety, Electronic and energy  
electrical and power component vocabulary

5 Additional component Namespace gap  
families assessment

6 Manufacturer and BOM MPN, SKU, revision and  
mapping BOM cross-reference

## **7 Governance and Versioned controlled**

## **maintenance vocabulary**

Initial implementation should concentrate on `.actuator`,  
`.endeffector`, `.reducer`, `.encoder`, `.roboticjoint`,  
`.rollingbearing`, `.mechanicalinterface`, `.robotsensor`,  
`.electricalconnector` and `.fastener`.

These categories provide a practical foundation for expanding the  
remainder of the portfolio.

## **10\. Intended application**

The PITN taxonomy is designed to support component identification and  
information relationships throughout robotics manufacturing.

Its potential applications include:

* Humanoid robot manufacturing.  
* Industrial robot manufacturing.  
* Collaborative robot manufacturing.  
* Mobile robot manufacturing.  
* Robotic arm and manipulator manufacturing.  
* Robotic hand and gripper manufacturing.  
* Motion and transmission systems.  
* Robotic sensing and perception hardware.  
* Electrical and power infrastructure.  
* Replacement-part identification.  
* Component sourcing and procurement.  
* Assembly and configuration management.  
* Maintenance, repair and refurbishment.  
* Component recovery and reuse.

## **11\. Foundational classification principle**

PITN's 36 namespaces provide the initial classification architecture for  
physical robotics components, parts and assemblies.

The expanded taxonomy provides the terminology needed to classify those  
items at increasingly precise levels.

The intended relationship is:

**Physical Component → Namespace → Preferred Terminology → Component**  
**Type → Technical Attributes → Manufacturer Identity → BOM Position →**  
**Lifecycle Records**

The value of the architecture lies in connecting a physical component to  
the information that identifies, describes, specifies, sources,  
configures and tracks it.

**POWER IN THE NUMBERS (PITN)**

**CONNECT THE PHYSICAL COMPONENT TO THE INFORMATION THAT ALREADY**  
**DESCRIBES IT.**
