# A 34-NAMESPACE COMPONENT IDENTITY ARCHITECTURE AND COMMERCIAL SUPPLY-CHAIN FRAMEWORK

## A Humanoid Robotics Parts Economy Built on POWER IN THE NUMBERS

**Architecture Foundation:** POWER IN THE NUMBERS (PITN)  
**Physical Component Identity and BOM Application:** ROBOPARTS.ai  
**Commercial Parts Economy Concept:** HumanoidParts.ai  
**Author:** Aaron Bailot  
**Founder and Sole Owner:** POWER IN THE NUMBERS, LLC  
**ORCID:** 0009-0006-2810-6829  
**Version:** 1.0.0  
**Date:** December 11, 2026  
**Document Status:** 34-Namespace Architecture and Commercial Supply-Chain Framework

---

## 1. EXECUTIVE THESIS

Humanoid robotics is developing into more than a market for complete robots.

It is creating an expanding industrial ecosystem of physical components, component manufacturers, specialist suppliers, distributors, integrators, replacement-part providers, and service organizations.

Every humanoid robot depends on a complex collection of physical components:

- Actuators and motors
- Reducers and bearings
- Encoders and force/torque sensors
- Cameras and vision hardware
- Compute and control modules
- Battery systems and electrical infrastructure
- Robotic hands and finger actuators
- Wiring harnesses and electrical connectors
- Structural components and kinematic links
- Thermal-management components
- Fasteners and miscellaneous hardware

As humanoid production scales, identifying and sourcing these components becomes an increasingly important manufacturing and procurement challenge.

The opportunity extends beyond building the robot.

It is the opportunity to organize, identify, connect, and commercialize the parts economy beneath the robot.

**HumanoidParts.ai** is conceived as a gateway into this emerging economy.

Its foundation is the **34-namespace blockchain/Web3 physical component classification and identity architecture established by POWER IN THE NUMBERS (PITN).**

Through this architecture, individual components and assemblies can be classified, assigned persistent identity references, and connected to the commercial and technical information that describes them.

The intended commercial information structure is:

**Supplier → Part → Specification → Price → MOQ → Lead Time → Location → Certification → Alternatives → Compatibility → Availability**

The objective is to connect the physical component, its digital identity, and its commercial supply-chain information.

This document establishes the relationship between three distinct layers:

1. **POWER IN THE NUMBERS (PITN):** The shared namespace, classification, and physical identity architecture.
2. **ROBOPARTS.ai:** The physical component identity, manufacturer part-number relationships, BOM, and technical information application.
3. **HumanoidParts.ai:** The commercial parts discovery, supplier relationships, sourcing, and marketplace information concept.

The three layers are complementary. HumanoidParts.ai does not replace the PITN identity foundation or the ROBOPARTS.ai component and BOM application.

---

## 2. THE ILLUSTRATIVE HUMANOID COMPONENT INVENTORY

The following inventory establishes an example configuration for demonstrating how PITN's 34 namespaces can classify and connect the parts of a humanoid robot.

These quantities are illustrative planning inputs. They are not a verified universal bill of materials, and actual quantities depend on robot architecture, actuator design, integration choices, redundancy, manufacturer specifications, and the depth at which individual components are counted.

| Component category | Illustrative quantity |
|---|---:|
| Actuators | 32 |
| Motors | 28 |
| Reducers | 24 |
| Bearings | 42 |
| Force/torque sensors | 10 |
| Encoders | 24 |
| Cameras | 12 |
| Compute modules | 2 |
| Battery system | 1 |
| Battery management system (BMS) | 1 |
| Robotic hands | 2 |
| Finger actuators | 20 |
| Wiring harness system | 1 |
| Structural components | Configuration-dependent |
| Thermal components | Configuration-dependent |
| Fasteners and miscellaneous hardware | Configuration-dependent |

This inventory demonstrates why component-level classification matters.

A robot is not simply a collection of major assemblies. It is a hierarchy of identifiable physical products, subassemblies, and constituent parts.

For example:

- A robotic hand contains multiple finger mechanisms.
- Finger mechanisms may contain independently identifiable actuators.
- An actuator may contain a motor, reducer, encoder, and associated mechanical interfaces.
- A battery system may contain battery modules, individual cells, power electronics, and a battery management system.
- A vision system may contain cameras, vision sensors, integrated modules, and associated circuit boards.
- A robotic joint may contain an actuator, reducer, encoder, bearings, mechanical interfaces, and structural links.

The distinction between an assembly and its constituent components is essential.

A motor integrated into an actuator should not automatically be counted as an additional independent actuator. It can retain its own component identity when independently manufactured, procured, tracked, or serviced.

Likewise, the quantities in this example should not be summed indiscriminately to establish a total unique-part count. Some components are nested within assemblies, while others may be integrated into commercially supplied modules.

For example, the 28 motors may be constituent parts of some of the 32 actuator assemblies. The 24 reducers may likewise be incorporated into actuator or joint assemblies. The quantities represent different classification and BOM levels, not necessarily separate standalone products.

A manufacturer must determine the approved engineering BOM, actual physical configuration, and counting rules before using these quantities for production procurement.

---

## 3. THE 34-NAMESPACE CLASSIFICATION FOUNDATION

PITN establishes **34 dedicated namespace categories across eight principal areas of robotics manufacturing.**

Each namespace provides a classification reference for a corresponding physical component, product, or assembly.

The 34 namespaces are organized as follows.

### A. Core Robot Systems and Assemblies

| No. | Namespace | Component classification | Humanoid application |
|---:|---|---|---|
| 1 | `.robotsystem` | Complete robot systems | Complete humanoid robot identity and system-level BOM |
| 2 | `.roboticarm` | Robotic arm assemblies | Left and right arm assemblies |
| 3 | `.roboticleg` | Robotic leg assemblies | Left and right leg assemblies |
| 4 | `.robotichand` | Robotic hand assemblies | Two independently identifiable hands |
| 5 | `.roboticwrist` | Robotic wrist assemblies | Wrist mechanisms and their interfaces |

These namespaces establish the top-level identity structure for complete robots and their principal assemblies.

A manufacturer can associate individual arms, legs, hands, and wrists with a parent robot identity and their corresponding BOM positions.

A complete robot can retain its system-level identity while each assembly and independently tracked constituent component retains its own identity and relationship to the parent system.

### B. Joint, Motion, and Kinematic Components

| No. | Namespace | Component classification | Humanoid application |
|---:|---|---|---|
| 6 | `.roboticjoint` | Complete robotic joint assemblies | Shoulder, elbow, wrist, hip, knee, and ankle assemblies |
| 7 | `.kinematiclink` | Structural links within kinematic chains | Limb links and articulated structural members |
| 8 | `.actuator` | Motion-producing devices and assemblies | 32 illustrative actuator positions and 20 finger-actuator positions |
| 9 | `.reducer` | Mechanical reduction mechanisms | 24 illustrative gear reducers |
| 10 | `.mechanicalinterface` | Mechanical interfaces and mounting connections | Flanges, couplers, adapters, mounts, and interfaces |
| 11 | `.encoder` | Position and velocity feedback devices | 24 illustrative encoders |

The distinction between these categories enables a manufacturer to identify a complete robotic joint separately from its actuator, reducer, encoder, and mechanical interfaces.

#### Actuator and motor identity

The illustrative inventory contains 32 actuators and 28 motors.

These are separate inventory classifications for demonstration purposes, not necessarily 60 independent motion-producing assemblies.

An actuator may incorporate a motor, reducer, encoder, and mechanical interface. Where the motor is independently manufactured, sourced, specified, or serviced, it can receive its own component identity while retaining a relationship to its parent actuator assembly.

The `.actuator` namespace provides the classification for the motion-producing device or assembly. The motor remains identifiable as a constituent component where the manufacturer's product structure and tracking requirements justify an independent identity.

This allows HumanoidParts.ai to distinguish between:

- Complete actuator products
- Independently supplied motors
- Integrated actuator modules
- Constituent motor components
- Replacement motor products
- Complete actuator replacement assemblies

The original manufacturer part number remains associated with each independently identified product.

#### Robotic joint identity

The `.roboticjoint` namespace identifies the complete joint assembly as a functional and mechanical unit.

A joint can be connected to subordinate identities for its actuator, reducer, encoder, bearings, mechanical interfaces, and structural links.

This distinction allows a manufacturer to identify the complete joint without losing the identities of the components installed inside it.

### C. Mechanical Components

| No. | Namespace | Component classification | Humanoid application |
|---:|---|---|---|
| 12 | `.fastener` | Bolts, screws, nuts, washers, and fastening products | Structural, mechanical, and assembly hardware |
| 13 | `.rollingbearing` | Rolling-element bearings | 42 illustrative bearing positions |

Fasteners and bearings are important examples of why a humanoid parts economy cannot focus exclusively on high-value electronics and actuators.

Small mechanical components can be distributed across dozens of assemblies and may require detailed dimensional, material, load, and compatibility information.

A bearing record may include:

- Manufacturer
- Manufacturer part number
- Bearing type
- Bore diameter
- Outside diameter
- Width
- Load rating
- Speed rating
- Material
- Lubrication information
- Technical documentation
- Alternatives and compatibility evidence

The `.rollingbearing` namespace identifies rolling-element bearings. Other bearing types, bushings, and plain-bearing products should be described accurately in their product records and classified according to the applicable PITN classification rules.

A fastener record may include:

- Thread specification
- Length
- Head type
- Material
- Strength classification
- Coating
- Dimensional specifications
- Manufacturer part number

### D. Sensors and Perception

| No. | Namespace | Component classification | Humanoid application |
|---:|---|---|---|
| 14 | `.robotsensor` | General robotic sensors | Environmental, motion, and feedback sensing |
| 15 | `.sensingmodule` | Integrated sensing assemblies | Combined sensing devices and electronics |
| 16 | `.torquesensor` | Torque measurement devices | Joint and mechanism torque measurement |
| 17 | `.forcesensor` | Force measurement devices | Contact and load measurement |
| 18 | `.forcetorque` | Combined force/torque sensing devices | Ten illustrative combined force/torque sensor positions |
| 19 | `.safetysensor` | Safety-related sensing hardware | Presence, contact, and protective sensing |

The ten force/torque sensors in the example are classified under `.forcetorque` when they are combined force-and-torque devices.

Individual force-only and torque-only products can be classified under their respective namespaces.

The distinction allows component records to retain their actual product identity rather than being grouped under a broad, inaccurate sensor category.

The `.robotsensor` namespace provides a general classification for robotic sensing devices. More specific namespaces provide additional distinctions where the physical product and its function justify them.

A device must not be counted multiple times merely because it has relationships with more than one functional classification.

### E. Control Systems

| No. | Namespace | Component classification | Humanoid application |
|---:|---|---|---|
| 20 | `.controlsystem` | Complete control systems | Robot-wide control architecture |
| 21 | `.robotcontroller` | Robot controller hardware | Compute modules performing robot-control functions |
| 22 | `.safetycontroller` | Dedicated safety-related controller hardware | Independently identifiable safety-control devices |

The two compute modules in the illustrative inventory may be classified under `.robotcontroller` when they perform robot-control functions.

Their exact classification depends on their actual product role. A general-purpose computing module should not automatically be represented as a dedicated safety controller.

A battery management system may communicate with the robot control system, but that relationship does not make the BMS a robot controller.

The `.safetycontroller` namespace provides a distinct classification for hardware specifically performing safety-related control functions. Its presence does not itself establish a safety certification or compliance status.

### F. Energy, Electrical, and Power Infrastructure

| No. | Namespace | Component classification | Humanoid application |
|---:|---|---|---|
| 23 | `.batterymodule` | Battery assemblies and battery packs | One illustrative battery system |
| 24 | `.batterycell` | Individual battery cells | Individually identifiable cells where tracked |
| 25 | `.powerconverter` | Electrical power-conversion devices | Voltage conversion and power electronics |
| 26 | `.powerdistribution` | Power distribution assemblies | Distribution of electrical power |
| 27 | `.circuitboard` | Printed circuit boards and board assemblies | BMS circuit board and other electronic boards |
| 28 | `.electricalconnector` | Electrical connectors | Power, control, sensor, and communication connections |
| 29 | `.cableharness` | Cable and wiring harness assemblies | One illustrative wiring harness system |

#### Battery management system classification

The illustrative BMS is an identifiable functional assembly associated with the battery system.

Its classification depends on its physical implementation:

- A BMS circuit board is classified under `.circuitboard`.
- An integrated BMS assembly can be represented through its appropriate parent assembly and component relationships.
- Power-conversion components retain their `.powerconverter` identities.
- Power-distribution components retain their `.powerdistribution` identities.
- Battery packs and modules retain their `.batterymodule` identities.
- Individually tracked battery cells retain their `.batterycell` identities.

This preserves the distinction between the battery system, battery cells, BMS electronics, and power infrastructure.

### G. Vision Systems

| No. | Namespace | Component classification | Humanoid application |
|---:|---|---|---|
| 30 | `.visionmodule` | Integrated vision assemblies | Integrated humanoid perception systems |
| 31 | `.visionsensor` | Individual vision sensing devices | Vision sensors and depth-sensing devices |
| 32 | `.cameramodule` | Camera and camera assemblies | Twelve illustrative camera positions |

The twelve cameras can be independently identified under `.cameramodule`.

Where an individual camera sensor or an integrated vision assembly is separately manufactured or supplied, it can retain its own identity under the corresponding namespace.

This allows camera hardware to be connected to its specifications, interface requirements, firmware references, calibration records, and installed location.

### H. Interaction and Tooling

| No. | Namespace | Component classification | Humanoid application |
|---:|---|---|---|
| 33 | `.endeffector` | End effectors, grippers, and robotic tools | Hand interaction and task-specific tooling |
| 34 | `.toolchanger` | Tool-changing mechanisms | Interchangeable tooling and associated interfaces |

The two robotic hands are classified under `.robotichand`.

Their individual fingers, articulation mechanisms, sensors, actuators, and interfaces are associated through subordinate component identities and BOM relationships.

The hands themselves are not substitutes for their constituent component records.

The `.endeffector` namespace classifies end effectors, grippers, and task-specific tools. A humanoid hand may function as an end effector, but its hand assembly identity and its constituent component identities should remain distinct.

---

## 4. THE EXPANSION FROM 27 TO 34 NAMESPACES

The current PITN component classification architecture contains 34 namespaces, not 27.

The earlier 27-namespace manufacturing document is a historical version and is superseded by this 34-namespace specification.

The seven additional namespaces are:

| Added namespace | Component classification | Why the distinction matters |
|---|---|---|
| `.roboticjoint` | Complete robotic joint assemblies | Separates a complete joint from its actuator and constituent mechanical components |
| `.kinematiclink` | Structural links within kinematic chains | Identifies articulated structural members and their relationships |
| `.rollingbearing` | Rolling-element bearings | Provides a specific classification for bearing products |
| `.safetycontroller` | Dedicated safety-related controller hardware | Separates safety-control hardware from general robot controllers |
| `.powerdistribution` | Power distribution assemblies | Distinguishes electrical distribution from power conversion |
| `.circuitboard` | Printed circuit boards and board assemblies | Identifies board-level electronics and revisions |
| `.electricalconnector` | Electrical connectors | Separately identifies connectors used in power, control, and signal systems |

These additions provide more specific classification distinctions for physical products that otherwise risk being grouped within broader categories.

For example:

- A complete robotic joint is distinguishable from the actuator installed inside it.
- A kinematic link is distinguishable from the joint connecting it to another link.
- A rolling-element bearing is distinguishable from a complete mechanical interface.
- A safety controller is distinguishable from a general-purpose robot controller.
- Power distribution is distinguishable from power conversion.
- A circuit board is distinguishable from the complete control system.
- An electrical connector is distinguishable from the cable harness containing it.

The resulting architecture is a 34-namespace classification foundation. The seven additional categories are part of the current architecture and must be included in current descriptions, manufacturer materials, and future documentation.

The former 27-namespace document must not be used as the current namespace register.

---

## 5. STRUCTURAL, THERMAL, AND MISCELLANEOUS COMPONENTS

Not every physical component requires its own dedicated namespace.

The 34-namespace architecture supports the classification of additional components through the appropriate existing namespace and their parent assembly relationships.

The following examples demonstrate this approach.

| Component | Appropriate PITN classification |
|---|---|
| Structural links | `.kinematiclink` |
| Mechanical brackets and mounts | `.mechanicalinterface` |
| Mechanical fasteners | `.fastener` |
| Rolling bearings | `.rollingbearing` |
| Robotic joint assemblies | `.roboticjoint` |
| Robot frame and chassis | `.robotsystem` and appropriate assembly relationships |
| Thermal-management assembly | Appropriate parent system or subsystem identity |
| Thermal control electronics | `.circuitboard` or `.controlsystem`, according to function |
| Cooling-related power electronics | `.powerconverter` or `.powerdistribution`, where applicable |
| Electrical cooling interfaces | `.electricalconnector` |
| Cooling wiring | `.cableharness` |

Thermal components do not have a dedicated namespace in this 34-category architecture. They can nevertheless be represented as identifiable products and assemblies within the appropriate system hierarchy.

The same principle applies to structural frames, housings, brackets, seals, and other miscellaneous hardware.

The objective is accurate classification within the existing 34 namespaces, not creating an artificial namespace for every physical part.

A component's primary classification should reflect its actual physical product type and function. Its additional relationships should be represented through the associated component, assembly, and BOM records.

---

## 6. THE HUMANOIDPARTS.AI COMMERCIAL INFORMATION MODEL

The 34 PITN namespaces establish the physical component classification and identity foundation.

HumanoidParts.ai extends that foundation into the commercial supply chain.

The intended information sequence is:

**Supplier → Part → Specification → Price → MOQ → Lead Time → Location → Certification → Alternatives → Compatibility → Availability**

Each component identity can become the reference point for its associated supplier, technical, and commercial records.

### 6.1 Supplier

Identifies the company manufacturing, distributing, or supplying a component.

Potential fields:

- Supplier name
- Supplier identity reference
- Manufacturer or distributor status
- Company location
- Sales and technical contacts
- Official website
- Supplier product catalogue
- Geographic service regions
- Supplier verification status
- Source of information
- Date last verified

A manufacturer and its authorized distributor should be distinguishable.

The record should identify whether the supplier is the original manufacturer, an authorized distributor, an independent reseller, or another supply-chain participant.

### 6.2 Part

Identifies the actual physical product being offered.

Potential fields:

- PITN identity reference
- PITN namespace
- Component name
- Manufacturer
- Manufacturer part number (MPN)
- Supplier SKU
- Product description
- Product image
- Product category
- Product revision
- Product status
- Parent assembly relationship
- Datasheet and drawing references

The PITN identity reference connects the component to its associated information without replacing its original manufacturer identifiers.

The manufacturer part number remains an important source identifier. A supplier SKU is a separate commercial identifier and should not be substituted for the manufacturer's part number.

### 6.3 Specification

Provides the technical information required to evaluate a component.

Examples include:

| Component | Relevant specifications |
|---|---|
| Actuator | Torque, speed, power, voltage, dimensions, and control interface |
| Motor | Type, rated power, voltage, speed, torque, and mounting |
| Reducer | Reduction ratio, backlash, rated torque, and dimensions |
| Bearing | Type, bore, outside diameter, width, and load rating |
| Force/torque sensor | Measurement range, accuracy, resolution, and interface |
| Encoder | Resolution, accuracy, interface, and operating range |
| Camera | Resolution, frame rate, field of view, and interface |
| Compute module | Processor, memory, power, interfaces, and operating environment |
| Battery system | Chemistry, voltage, capacity, energy, and discharge characteristics |
| BMS | Cell monitoring, protection functions, communication, and supported configuration |
| Hand | Degrees of freedom, payload, interfaces, and actuation arrangement |
| Finger actuator | Force, speed, travel, dimensions, and control interface |
| Wiring harness | Conductor count, gauge, connectors, length, and electrical ratings |
| Structural component | Dimensions, material, mass, strength, and mounting interfaces |
| Thermal component | Heat-transfer capacity, operating range, dimensions, and interfaces |
| Fastener | Thread, length, material, strength, and coating |

Specifications should be associated with the correct manufacturer product and revision.

Where a specification is not supplied or verified, the record should identify it as unavailable or unknown rather than filling the field with an assumed value.

### 6.4 Price

Commercial pricing information can include:

- Unit price
- Currency
- Quantity-based pricing
- Volume discounts
- Price validity period
- Quotation date
- Supplier quotation reference
- Shipping and other commercial conditions

Prices should be clearly distinguished between published catalogue prices, indicative prices, and supplier-confirmed quotations.

A historical quotation should not be presented as a current price without a new verification.

### 6.5 Minimum Order Quantity (MOQ)

Identifies the minimum quantity a supplier is prepared to sell under the stated commercial terms.

Potential information:

- Minimum order quantity
- Packaging quantity
- Standard order multiple
- Sample availability
- Production-order minimum
- Supplier-specific restrictions

MOQ can vary by product, revision, supplier, region, and commercial agreement.

### 6.6 Lead Time

Connects the component to its expected supply timeline.

Potential fields:

- Standard lead time
- Quoted lead time
- Production lead time
- Shipping lead time
- Estimated delivery date
- Quotation date
- Supplier confirmation status

Estimated and supplier-confirmed lead times should never be presented as equivalent.

The record should identify whether the time represents manufacturing, dispatch, transit, or total delivery.

### 6.7 Location

Identifies where the manufacturer, supplier, or available inventory is located.

Potential fields:

- Manufacturer country
- Supplier country
- Manufacturing location
- Distribution location
- Warehouse location
- Inventory location
- Shipping origin
- Applicable regional supply restrictions

Manufacturing origin, supplier headquarters, distributor location, and inventory location are separate data points and should not be conflated.

### 6.8 Certification and Technical Evidence

Connects the component to applicable supporting documentation.

Potential records include:

- Manufacturer declarations
- Product certificates
- Test reports
- Material declarations
- Quality documentation
- Regulatory documentation
- Technical datasheets
- Inspection records
- Traceability documentation

A certification record should identify its issuing body, scope, applicable product or revision, document reference, and validity where applicable.

A listed certificate is not automatically proof that the component or complete robot satisfies every applicable requirement.

The record should distinguish a certificate, declaration, test report, inspection record, and technical datasheet. These are different forms of evidence.

### 6.9 Alternatives

Allows users to discover alternative products when a preferred component is unavailable, discontinued, too expensive, or unsuitable.

Potential fields:

- Alternative manufacturer
- Alternative MPN
- Alternative supplier
- Technical comparison
- Dimensional comparison
- Interface comparison
- Availability
- Price comparison
- Validation status

An alternative listing is not proof of interchangeability.

An alternative component should be classified as a candidate until its mechanical, electrical, control, environmental, and other applicable requirements have been evaluated.

### 6.10 Compatibility

Connects components through their relevant technical and physical relationships.

Examples:

- Motor-to-actuator compatibility
- Actuator-to-reducer compatibility
- Reducer-to-joint compatibility
- Encoder-to-controller compatibility
- Sensor-to-control-system compatibility
- Camera-to-compute interface compatibility
- Battery-to-BMS compatibility
- Connector-to-harness compatibility
- Structural-interface compatibility
- Hand-to-wrist mechanical compatibility

Compatibility records should distinguish between:

- Manufacturer-declared compatibility
- Engineering-reviewed compatibility
- Tested compatibility
- Conditionally compatible
- Unverified compatibility
- Incompatible

A component's presence in the same BOM or namespace does not establish that it is compatible with another component.

### 6.11 Availability

Provides the current commercial supply status.

Potential fields:

- In stock
- Available to order
- Made to order
- Limited availability
- Backordered
- Discontinued
- Lead-time dependent
- Supplier-confirmed inventory
- Last inventory update

Availability is time-sensitive. Each record should include its source and last verification date.

A supplier's general statement of availability should not be represented as confirmed inventory unless the supplier has confirmed the actual quantity and relevant location.

---

## 7. CONNECTING THE 34 NAMESPACES TO THE HUMANOID PARTS ECONOMY

The relationship between PITN and HumanoidParts.ai can be expressed as follows:

| Architecture layer | Function |
|---|---|
| PITN 34 namespaces | Classifies the component |
| Persistent component identity | Establishes its identity reference |
| ROBOPARTS.ai | Connects component identity, BOM, manufacturer part numbers, and technical information |
| HumanoidParts.ai | Connects identified components to commercial supplier and marketplace information |
| Supplier records | Identify manufacturers, distributors, and supply sources |
| Commercial records | Provide price, MOQ, lead time, and availability |
| Technical records | Provide specifications, documentation, and compatibility relationships |
| Lifecycle records | Connect installation, replacement, and component history |

This creates a relationship between the physical part and the commercial ecosystem supplying it.

The same component identity can be associated with multiple suppliers, multiple commercial offers, multiple revisions, and multiple alternative products.

The supplier's SKU does not become the component's universal identity.

The manufacturer's original part number remains preserved.

A manufacturer may maintain one product record while several suppliers offer that product under different supplier SKUs and commercial terms.

Likewise, different manufacturers may offer products that appear similar but differ in dimensions, materials, revisions, electrical characteristics, performance, or interface requirements.

The identity model must preserve these distinctions rather than merging them into one generic product record.

---

## 8. ILLUSTRATIVE HUMANOIDPARTS.AI COMPONENT RECORD

The following is an example of how an individual component could appear in the proposed information model.

### Example: Humanoid Joint Actuator

| Attribute | Illustrative record |
|---|---|
| PITN namespace | `.actuator` |
| Component | Robotic joint actuator |
| PITN identity | Persistent component reference |
| Manufacturer | Supplier-provided |
| MPN | Manufacturer-provided |
| Supplier SKU | Supplier-provided |
| Specification | Torque, speed, power, voltage, and dimensions |
| Price | Supplier quotation or published price |
| MOQ | Supplier-confirmed quantity |
| Lead time | Supplier-confirmed or estimated |
| Location | Manufacturing or inventory location |
| Certification | Supporting documentation, if applicable |
| Alternatives | Other identified actuator products |
| Compatibility | Applicable joint, reducer, and control interfaces |
| Availability | Supplier-confirmed inventory or order status |

This record can be connected to its parent `.roboticjoint` assembly and the corresponding `.robotsystem` BOM.

The same information model can be applied to bearings, motors, reducers, sensors, cameras, batteries, connectors, circuit boards, and all other applicable components within the 34 namespaces.

The example is an information-model illustration. Supplier, product, pricing, certification, and availability values must be populated from actual source records.

---

## 9. FROM ONE HUMANOID TO AN INDUSTRIAL PARTS ECONOMY

The commercial opportunity becomes more significant when the component model is extended across multiple robot manufacturers and product families.

Consider an illustrative ecosystem containing:

- Humanoid manufacturers
- Actuator manufacturers
- Motor manufacturers
- Reducer manufacturers
- Bearing manufacturers
- Sensor manufacturers
- Camera manufacturers
- Compute suppliers
- Battery manufacturers
- Connector and cable suppliers
- Structural component manufacturers
- Robotics distributors
- Replacement-part suppliers
- Service and refurbishment providers

Each company maintains its own products, part numbers, specifications, commercial conditions, and technical documentation.

HumanoidParts.ai is intended to connect these independent sources through a consistent component identity and classification foundation.

A supplier could associate multiple products with their respective PITN namespace categories.

A manufacturer could identify the components required for a particular robot configuration.

An engineer could retrieve technical specifications and examine alternative components.

A procurement team could compare suppliers, pricing, MOQ, lead times, and availability.

A service organization could locate replacement products and their associated technical records.

A distributor could connect its commercial offers to the corresponding manufacturer's product identity while retaining its own SKU and quotation information.

The commercial value is in connecting the information needed to move from component identification to informed sourcing.

The objective is not to force every participant into one proprietary product database. It is to provide a shared classification and identity reference through which independently maintained information can be associated.

---

## 10. THE ECONOMIC OPPORTUNITY

The economic case is not limited to the purchase price of individual components.

Manufacturers also incur information costs when they:

- Identify individual parts.
- Reconcile manufacturer and supplier part numbers.
- Locate technical documentation.
- Verify component revisions.
- Compare specifications.
- Investigate compatibility.
- Request quotations.
- Resolve supplier discrepancies.
- Search for replacement components.
- Maintain BOM information.
- Reconstruct component histories.

PITN's identity and classification architecture is intended to reduce duplicated information work by establishing reusable component identity references and structured information relationships.

ROBOPARTS.ai extends that foundation into component identity and BOM information.

HumanoidParts.ai extends the same foundation into the sourcing and commercial information environment.

The potential benefits include:

- Less repeated component identification.
- More consistent BOM classification.
- Faster retrieval of component information.
- Improved supplier and manufacturer record relationships.
- More accessible technical comparisons.
- Better visibility into sourcing alternatives.
- More structured procurement information.
- Improved component replacement and lifecycle retrieval.

These are intended operational benefits, not guaranteed savings.

Actual savings require manufacturer-specific measurement, supplier-data quality, implementation, and workflow validation.

Potential measurements include:

- Time required to identify a component.
- Time required to locate an authoritative datasheet.
- Time required to reconcile manufacturer and distributor identifiers.
- Time required to identify compatible alternatives.
- Time required to obtain and compare quotations.
- Number of duplicate or conflicting component records.
- Time required to reconstruct a component's installation or replacement history.

The commercial value can be assessed through measurable information and procurement workflows rather than unsupported savings estimates.

---

## 11. RELATIONSHIP TO EXISTING MANUFACTURER SYSTEMS

HumanoidParts.ai and PITN are intended to complement existing manufacturer systems.

| Existing system | Information relationship |
|---|---|
| ERP | Supplier, purchasing, inventory, and commercial records |
| PLM | Product structures, engineering revisions, and lifecycle records |
| MES | Production execution and manufacturing records |
| CAD | Component geometry and assembly references |
| PDM | Engineering files and document revisions |
| QMS | Quality information and supporting evidence |
| WMS | Warehouse, stock, and inventory-location records |
| CMMS | Maintenance, service, and equipment records |
| Supplier systems | Manufacturer and supplier product information |

PITN provides the shared namespace and persistent identity foundation.

ROBOPARTS.ai connects component identities and BOM relationships.

HumanoidParts.ai connects those identified components to supplier and commercial information.

The objective is not to replace existing systems or require every supplier to adopt one database.

It is to provide a consistent way to identify the physical component and connect the information already maintained by different organizations.

The manufacturer's original systems remain authoritative for their respective records. The PITN identity architecture provides a common reference through which authorized information can be associated and retrieved.

### 11.1 Manufacturer integration relationship

A manufacturer can associate PITN identity references with its existing product and component records.

For example:

1. The manufacturer identifies the physical component or assembly.
2. The component is classified within the appropriate PITN namespace.
3. Its PITN identity reference is associated with the manufacturer's original part number and product record.
4. The manufacturer's BOM establishes the component's parent assembly and position.
5. Authorized technical, supplier, quality, procurement, and lifecycle information is associated with the component identity.
6. Existing manufacturer systems continue to maintain their authoritative records.
7. Agreed interfaces, APIs, data exchange methods, or authorized retrieval workflows connect the relevant information.

The manufacturer's MPN, serial number, revision, and internal record identifiers are preserved.

The PITN identity reference does not replace those identifiers. It provides an additional common reference through which their associated information can be organized.

### 11.2 Architecture and implementation status

PITN's `.actuator` identity framework is an existing PITN implementation example. PITN has used its namespace and structured identity approach to establish and register a robotics-related component identity. The associated PITN identity and implementation workflow has been used and tested within the PITN framework.

This is distinct from claiming that every external manufacturer's ERP, PLM, MES, QMS, WMS, or CMMS environment is already connected.

A manufacturer-specific implementation maps its own authoritative records, permissions, interfaces, and workflows to the shared identity structure.

The distinction is between an existing functioning PITN identity framework and the configuration of a particular manufacturer's systems and records.

The 34-namespace classification architecture is intended to provide the shared component vocabulary and identity structure for that work.

---

## 12. DATA INTEGRITY AND MARKETPLACE TRUST

The usefulness of a humanoid parts marketplace depends on the quality and provenance of its information.

Accordingly, commercial records should distinguish:

- Manufacturer-provided information
- Authorized distributor information
- Supplier-submitted information
- Third-party technical documentation
- Independently verified information
- Estimated commercial information
- Confirmed quotations
- Confirmed inventory
- Engineering-reviewed compatibility
- Tested compatibility

Every commercial or technical record should retain its source and relevant update date.

A namespace does not itself prove authenticity, certification, compatibility, availability, or product quality.

Those claims require supporting records and appropriate verification.

The blockchain/Web3 namespace foundation establishes classification and identity references. The accuracy of associated commercial and technical information depends on its source, evidence, and verification process.

Where an identity is registered through a blockchain-based mechanism, that registration is evidence of the associated registration event. It should not be confused with independent verification of the physical product or the accuracy of every associated commercial or technical claim.

### 12.1 Source and evidence classification

A commercial information system should distinguish at least the following evidence states:

| Evidence state | Meaning |
|---|---|
| Manufacturer-provided | Supplied by the manufacturer |
| Distributor-provided | Supplied by a distributor |
| Supplier-submitted | Submitted by a supplier whose authorization status may require separate verification |
| Document-supported | Supported by an identifiable technical or commercial document |
| Independently verified | Checked against an identified independent source or process |
| Engineering-reviewed | Evaluated by an appropriately qualified engineering reviewer |
| Tested | Supported by an identified test and its result |
| Estimated | An estimate that has not been confirmed |
| Unknown | No sufficiently reliable information is available |

This prevents a product listing from implying that every field has been independently verified.

---

## 13. THE PITN `.ACTUATOR` IDENTITY EXAMPLE

PITN's `.actuator` identity work provides an existing example of the namespace and structured component identity approach.

The following identifier is the PITN example used in its robotics identity framework:

```text
hrx1mfg10001mdlax1ser000001bom001act001sup001mtr028bat001cam004sns012ctl001frm001ts175cmwt075kgdof040usfac001qc001ce001emc001war001srv001fw001prov001reg001v001.actuator
```

The identifier demonstrates how a compact namespace-based reference can organize multiple categories of robotics product and component information.

The segments are PITN-defined reference conventions. They are not universal industry codes and should be mapped to the authoritative manufacturer records before being used as operational references.

### 13.1 Identifier segment breakdown

| Identifier segment | PITN-defined interpretation | Manufacturer information relationship |
|---|---|---|
| `hrx1` | Product-family reference | Product family or platform classification |
| `mfg10001` | Manufacturer reference | Manufacturer master record |
| `mdlax1` | Model AX1 reference | Manufacturer product model |
| `ser000001` | Serial/unit reference | Physical unit or serial record |
| `bom001` | BOM reference | Bill of Materials record |
| `act001` | Actuator reference | Actuator component or assembly |
| `sup001` | Supplier reference | Supplier or source record |
| `mtr028` | Motor reference | Motor component or product record |
| `bat001` | Battery reference | Battery system or module record |
| `cam004` | Camera reference | Camera component record |
| `sns012` | Sensor reference | Sensor component record |
| `ctl001` | Controller reference | Control hardware or system record |
| `frm001` | Frame reference | Frame or structural assembly record |
| `ts175cm` | Encoded height value | 175 cm encoded value |
| `wt075kg` | Encoded weight value | 75 kg encoded value |
| `dof040` | Encoded degrees-of-freedom value | 40 encoded DoF value |
| `us` | Country reference | Country association, if defined by the applicable mapping |
| `fac001` | Facility reference | Facility or location record |
| `qc001` | Quality-control reference | Quality record |
| `ce001` | CE-related reference | Applicable CE-related documentation |
| `emc001` | EMC-related reference | Applicable electromagnetic compatibility documentation |
| `war001` | Warranty reference | Warranty record |
| `srv001` | Service reference | Service record |
| `fw001` | Firmware reference | Firmware record |
| `prov001` | Provenance reference | Provenance record |
| `reg001` | Registry reference | Registry record |
| `v001` | Identifier version reference | Identifier-format version |
| `.actuator` | Namespace | PITN actuator namespace |

The encoded values are references and encoded data. Their presence does not independently verify product specifications, manufacturing origin, certification, quality status, or the existence and accuracy of every referenced record.

For example:

- `ts175cm` encodes a height value of 175 cm.
- `wt075kg` encodes a weight value of 75 kg.
- `dof040` encodes a degrees-of-freedom value of 40.
- `ce001` is a CE-related record reference, not proof of CE conformity.
- `emc001` is an EMC-related record reference, not proof that testing or compliance has been completed.
- `reg001` is a registry reference, not the registration event itself.
- `v001` is an identifier-version reference, not a manufacturer product revision.

The encoded height, weight, and degrees-of-freedom values may describe a robot or product configuration rather than the actuator itself. The associated record must define what the value represents.

### 13.2 Identity and information relationships

The identifier is a compact reference, not a substitute for a complete product record or BOM.

Its purpose is to connect the identity reference to associated information maintained in the applicable records and systems.

A manufacturer can use this type of structure to relate:

- Product family
- Manufacturer
- Model
- Physical unit
- BOM
- Actuator
- Supplier
- Motor
- Battery
- Camera
- Sensors
- Controller
- Frame
- Physical characteristics
- Facility
- Quality records
- Compliance-related documentation
- Warranty
- Service
- Firmware
- Provenance
- Registry
- Identifier version

The detailed records remain necessary for authoritative specifications, actual serial numbers, drawings, test results, and commercial information.

### 13.3 Registration and privacy

PITN has documented a successful blockchain-based registration associated with its `.actuator` identity example.

Public documentation of this example intentionally excludes wallet addresses, transaction hashes, token identifiers, and other wallet-associated details.

The registration demonstrates PITN's use of blockchain-based registration for an identified digital reference. It should not be interpreted as independent verification of a physical robot, the accuracy of encoded product specifications, or the completion of every manufacturer-specific external system integration.

---

## 14. THE LARGER PITN ARCHITECTURE

HumanoidParts.ai operates as a commercial application concept within the broader POWER IN THE NUMBERS architecture.

| Initiative | Primary role |
|---|---|
| **PITN — POWER IN THE NUMBERS** | Shared blockchain/Web3 namespace and physical identity foundation |
| **ROBOPARTS.ai** | Component identity, BOM classification, MPN/SKU relationships, and component information |
| **HumanoidParts.ai** | Humanoid component discovery, supplier relationships, and commercial parts information |
| **ROBOTRONIC.ai** | Robotics integration, system architecture, and interoperability |
| **ROBOTRAITS.ai** | Robot traits, capabilities, and behavioral configurations |
| **ROBOAGENTIC.ai** | Agent identity, orchestration, authorization, and provenance |
| **ROBOASI.ai** | AI and associated knowledge infrastructure |
| **ROBORECYCLE.ai** | Component recovery, refurbishment, reuse, and lifecycle extension |

The 34 namespaces establish the physical component classification foundation.

The associated initiatives extend that foundation into the systems, capabilities, intelligence, applications, and lifecycle processes surrounding robotics.

The initiatives have distinct roles while remaining part of the broader PITN architectural framework.

---

## 15. STRATEGIC COMMERCIAL POSITION

Humanoid robotics will require more than manufacturers capable of building complete robots.

It will require an increasingly sophisticated network of companies capable of supplying, identifying, qualifying, distributing, replacing, and maintaining the components within those robots.

The parts economy is a distinct opportunity within the broader humanoid robotics industry.

HumanoidParts.ai is conceived to organize that opportunity through a commercial information layer built on PITN's 34-namespace physical component identity architecture.

Its central proposition is:

**Identify the component. Connect its information. Discover its suppliers. Compare its specifications. Understand its commercial availability. Establish its compatibility. Source the part.**

The intended commercial sequence is:

**Supplier → Part → Specification → Price → MOQ → Lead Time → Location → Certification → Alternatives → Compatibility → Availability**

This is the foundation of a connected humanoid parts economy.

The opportunity extends from an individual component to a manufacturer-wide BOM, and from one manufacturer's product family to a broader network of suppliers, distributors, integrators, replacement-part providers, and service organizations.

The commercial objective is to connect physical component identity with the information needed to evaluate and source the parts that make humanoid robotics possible.

---

## 16. FINAL POSITION

A humanoid robot is a complex physical product assembled from numerous assemblies and potentially thousands of individual manufactured parts.

Every component has an identity, a manufacturer, a specification, a place in the BOM, and potentially multiple suppliers, alternatives, and lifecycle records.

The challenge is not simply finding a component.

It is connecting the component to the complete information required to identify, evaluate, source, integrate, replace, and maintain it.

**PITN provides the 34-namespace blockchain/Web3 classification and identity architecture.**

**ROBOPARTS.ai provides the component identity and BOM application within the PITN architecture.**

**HumanoidParts.ai represents the commercial gateway concept connecting identified components to the broader humanoid parts economy.**

The opportunity is to connect the physical parts of humanoid robotics to the information and supply networks that make their manufacture and continued operation possible.

**FROM PHYSICAL COMPONENT IDENTITY TO THE HUMANOID PARTS ECONOMY.**

**POWER IN THE NUMBERS — CONNECT THE PHYSICAL COMPONENT TO THE INFORMATION THAT ALREADY DESCRIBES IT.**

---

## 17. REPOSITORY AND PUBLICATION REFERENCES

The following resources provide project context and supporting technical documentation:

- **ROBOPARTS.ai repository:** https://github.com/PITN374/ROBOPARTS.ai
- **ROBOPARTS.ai releases:** https://github.com/PITN374/ROBOPARTS.ai/releases
- **PITN technical architecture publication:** https://zenodo.org/records/24374150
- **PITN technical publication DOI:** https://doi.org/10.5281/zenodo.24374150
- **ROBOPARTS.ai project website:** https://www.roboparts.ai/
- **PITN website:** https://powerinthenumbers.ai/
- **PITN demonstration:** https://pitn.ai/#demo
- **Author ORCID:** https://orcid.org/0009-0006-2810-6829

The earlier file `PITN_27_NAMESPACE_MANUFACTURING_ARCHITECTURE.md` is a superseded historical document. This 34-namespace document is the current classification reference and should be used for current manufacturer, supplier, and commercial framework discussions.

The repository's other implementation and data-model documents should retain their own stated development status. A namespace architecture, a functioning identity workflow, a proposed application data model, and a production deployment are distinct deliverables and should not be represented as interchangeable evidence.

---

## 18. AUTHORSHIP, OWNERSHIP, AND RIGHTS

**Author:** Aaron Bailot  
**Founder and Sole Owner:** POWER IN THE NUMBERS, LLC  
**Architecture Foundation:** POWER IN THE NUMBERS (PITN)  
**ORCID:** 0009-0006-2810-6829

All Rights Reserved — Aaron Bailot / POWER IN THE NUMBERS (PITN).

PITN retains ownership of its original intellectual property, subject to separately identified third-party rights and applicable licenses.

Public documentation, technical evaluation, discussion, or participation does not transfer ownership or grant commercial implementation rights.

No commercial implementation, licensing, integration, redistribution, or derivative commercial-use rights are granted by this document. Such rights require a separate written agreement with the applicable rights holder.

This document does not assert patent registration or patent protection.

Third-party technologies, standards, products, and manufacturer information remain subject to their respective ownership rights and applicable terms.

**Aaron Bailot**  
Founder and Sole Owner  
**POWER IN THE NUMBERS, LLC**  
**POWER IN THE NUMBERS (PITN)**  
ORCID: 0009-0006-2810-6829

**All Rights Reserved.**
