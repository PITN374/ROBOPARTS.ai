Persistent Component Identity and Interoperable Robotics Infrastructure
A Manufacturer-Oriented Technical Architecture, Namespace Asset Framework, Implementation Model, Evidence Assessment, and Peer-Review Article
Author: Aaron Bailot
Founder and Sole Owner: POWER IN THE NUMBERS (PITN)
Organization: POWER IN THE NUMBERS, LLC
Architecture Foundation: POWER IN THE NUMBERS (PITN)
Primary Application: ROBOPARTS.ai
Publication Date: December 15, 2026
ORCID: 0009-0006-2810-6829
Contact: powerinthenumbers@pitn.ai

Abstract
Robotics manufacturing depends on the ability to identify physical components, distinguish products from individual serialized units, connect components to assemblies and Bills of Materials (BOMs), and retrieve the information needed to manufacture, assemble, operate, maintain, repair, replace, and retire robotic systems.

That information is distributed across manufacturers, suppliers, engineering applications, enterprise resource planning systems, product lifecycle management systems, manufacturing execution systems, quality systems, inventory platforms, maintenance systems, and robotics applications. Their identifiers and records serve different purposes and are not inherently interchangeable.

POWER IN THE NUMBERS (PITN) establishes a shared identity and namespace foundation intended to connect the physical component to the information that already describes it. Its robotics manufacturing classification architecture comprises 34 dedicated namespace categories across eight principal areas. These categories are represented by PITN's corresponding Web3 namespace TLD assets.

The namespace assets are distinct from the information records associated with them. A namespace provides a classification and naming environment. A registered name provides a digital reference within that environment. A component identity record describes a product or physical unit. A physical component is the actual manufactured object. The architecture connects these layers without treating them as interchangeable.

PITN maintains the 34 namespace assets as part of its own portfolio. The assets are associated with registry and API infrastructure and have corresponding reseller interfaces. Those interfaces provide a distribution option; they are not a required operating component of a manufacturer's direct acquisition. A manufacturer may acquire a namespace directly from PITN through a separately agreed transaction and use the acquired namespace subject to the applicable registry, platform, transfer, assignment, and use requirements. A manufacturer acquiring directly from PITN does not need to activate or operate PITN's reseller page merely to use the acquired namespace.

ROBOPARTS.ai applies the identity architecture to robotic components, manufacturer part numbers, product definitions, physical instances, assemblies, BOMs, technical information, evidence, and lifecycle relationships. The architecture is intended to complement existing manufacturer systems rather than replace them.

This article documents the architecture, namespace asset model, manufacturer acquisition pathway, component classification, identity relationships, implementation boundaries, and evidence requirements. It distinguishes existing PITN namespace and identity work from manufacturer-specific integration, production deployment, independent verification, and acceptance.

The purpose of this publication is to provide robotics manufacturers, component manufacturers, engineering organizations, software architects, integrators, and researchers with a precise basis for technical evaluation, direct namespace acquisition discussions, implementation planning, and independent peer review.

1. The Manufacturing Information Problem
A robot is a configured physical system assembled from products and components that may originate from many manufacturers and suppliers.

Each component may have its own:

Manufacturer and manufacturing organization.

Manufacturer part number (MPN).

Product family and model.

Engineering revision.

Serial number, lot, or batch.

Supplier and supplier-specific SKU.

Technical specifications and interfaces.

Drawings, CAD files, manuals, and datasheets.

Inspection, quality, and test records.

BOM position and parent assembly.

Installation, maintenance, repair, and replacement history.

These facts may be distributed across different systems.

System

Typical authoritative information

ERP

Materials, purchasing, suppliers, inventory, and transactions

PLM

Product definitions, revisions, engineering changes, and engineering BOMs

MES

Production orders, serials, work orders, and manufacturing history

CAD/PDM

Drawings, geometry, models, and document revisions

QMS

Inspections, nonconformances, corrective actions, and quality evidence

WMS

Receiving, inventory, warehouse locations, and material movements

CMMS/EAM

Maintenance, repairs, service events, and equipment history

Supplier platforms

Supplier identifiers, commercial SKUs, sourcing, availability, and documentation

Robotics systems

Robot configurations, assemblies, installed components, and system relationships

The same physical product can therefore be represented by different identifiers in different systems.

A manufacturer part number is not necessarily the same as a supplier SKU. A purchaser's internal material number is not necessarily the same as a product model. A serial number identifies an individual unit, not the complete product definition. A BOM line identifies a position or relationship, not necessarily a unique physical component.

The problem is not necessarily that the information does not exist. The problem is that the information may not be connected through a persistent, consistently resolvable identity.

PITN addresses this problem through a shared namespace and identity foundation that can associate existing identifiers and records without requiring participating organizations to abandon their own authoritative systems.

2. The PITN Architecture and Its Responsibilities
PITN is the shared identity and infrastructure foundation. ROBOPARTS.ai applies that foundation to robotics components and manufacturing information.

The central architecture is:

Physical Components → Digital Identity → Capabilities → Robots → Intelligence → Tasks → Applications

The manufacturer-oriented operating model is:

POWER IN THE NUMBERS → Namespace Assets → Component Identity → Manufacturer Information → BOMs and Assemblies → Evidence and Lifecycle → Robotics Applications

The broader PITN initiative structure includes:

Initiative

Architectural responsibility

POWER IN THE NUMBERS (PITN)

Shared identity, namespace, and information infrastructure

ROBOPARTS.ai

Component identity, classification, manufacturer information, BOM, and lifecycle relationships

ROBOTRONIC.ai

Related robotics technology and infrastructure

ROBOTRAITS.ai

Personality and behavioral framework for humanoid robots and autonomous AI agents

ROBOAGENTIC.ai

Agentic AI and manufacturer-facing implementation and integration framework

ROBOASI.ai

AI and knowledge infrastructure initiatives

ROBORECYCLE.ai

Recovery, refurbishment, reuse, and circular lifecycle initiatives

These initiatives are related but do not have identical responsibilities.

2.1 Separation of responsibilities
A manufacturer remains authoritative for its own product definitions, manufacturer part numbers, revisions, production records, quality records, engineering documentation, and manufacturing decisions.

Suppliers remain responsible for their own commercial and distribution records.

PITN provides the shared namespace and persistent identity foundation.

ROBOPARTS.ai applies that foundation to component identities, product records, physical units, assemblies, BOMs, and robot configurations.

ROBOAGENTIC.ai provides a related framework for implementation, integration, and authorized intelligent workflows.

The architecture is intended to complement existing ERP, PLM, MES, CAD, PDM, QMS, WMS, CMMS, supplier, and robotics systems. It does not require those systems to be replaced.

3. The 34-Namespace Robotics Manufacturing Classification Architecture
PITN establishes 34 dedicated namespace categories across eight principal areas of robotics manufacturing.

Each namespace provides a classification reference for a corresponding physical component, product, or assembly.

The 34 namespaces are organized as follows.

A. Core Robot Systems and Assemblies
No.

Namespace

Component classification

Humanoid application

1

.robotsystem

Complete robot systems

Complete humanoid robot identity and system-level BOM

2

.roboticarm

Robotic arm assemblies

Left and right arm assemblies

3

.roboticleg

Robotic leg assemblies

Left and right leg assemblies

4

.robotichand

Robotic hand assemblies

Two independently identifiable hands

5

.roboticwrist

Robotic wrist assemblies

Wrist mechanisms and their interfaces

These namespaces establish the top-level identity structure for complete robots and their principal assemblies.

A manufacturer can associate individual arms, legs, hands, and wrists with a parent robot identity and their corresponding BOM positions.

A complete robot can retain its system-level identity while each assembly and independently tracked constituent component retains its own identity and relationship to the parent system.

B. Joint, Motion, and Kinematic Components
No.

Namespace

Component classification

Humanoid application

6

.roboticjoint

Complete robotic joint assemblies

Shoulder, elbow, wrist, hip, knee, and ankle assemblies

7

.kinematiclink

Structural links within kinematic chains

Limb links and articulated structural members

8

.actuator

Motion-producing devices and assemblies

32 illustrative actuator positions and 20 finger-actuator positions

9

.reducer

Mechanical reduction mechanisms

24 illustrative gear reducers

10

.mechanicalinterface

Mechanical interfaces and mounting connections

Flanges, couplers, adapters, mounts, and interfaces

11

.encoder

Position and velocity feedback devices

24 illustrative encoders

The distinction between these categories enables a manufacturer to identify a complete robotic joint separately from its actuator, reducer, encoder, and mechanical interfaces.

Actuator and motor identity
The illustrative inventory contains 32 actuators and 28 motors.

These are separate inventory classifications for demonstration purposes, not necessarily 60 independent motion-producing assemblies.

An actuator may incorporate a motor, reducer, encoder, and mechanical interface. Where the motor is independently manufactured, sourced, specified, or serviced, it can receive its own component identity while retaining a relationship to its parent actuator assembly.

The .actuator namespace provides the classification for the motion-producing device or assembly. The motor remains identifiable as a constituent component where the manufacturer's product structure and tracking requirements justify an independent identity.

This distinction supports records for:

Complete actuator products.

Independently supplied motors.

Integrated actuator modules.

Constituent motor components.

Replacement motor products.

Complete actuator replacement assemblies.

The original manufacturer part number remains associated with each independently identified product.

Robotic joint identity
The .roboticjoint namespace identifies the complete joint assembly as a functional and mechanical unit.

A joint can be connected to subordinate identities for its actuator, reducer, encoder, bearings, mechanical interfaces, and structural links.

This allows a manufacturer to identify the complete joint without losing the identities of the components installed inside it.

C. Mechanical Components
No.

Namespace

Component classification

Humanoid application

12

.fastener

Bolts, screws, nuts, washers, and fastening products

Structural, mechanical, and assembly hardware

13

.rollingbearing

Rolling-element bearings

42 illustrative bearing positions

Fasteners and bearings are important examples of why a humanoid parts economy cannot focus exclusively on high-value electronics and actuators.

Small mechanical components can be distributed across many assemblies and may require detailed dimensional, material, load, and compatibility information.

A bearing record may include manufacturer, manufacturer part number, bearing type, bore, outside diameter, width, load rating, speed rating, material, lubrication, technical documentation, alternatives, and compatibility evidence.

The .rollingbearing namespace identifies rolling-element bearings. Other bearing types, bushings, and plain-bearing products should be described accurately and classified according to the applicable PITN classification rules.

A fastener record may include thread specification, length, head type, material, strength classification, coating, dimensional specifications, and manufacturer part number.

D. Sensors and Perception
No.

Namespace

Component classification

Humanoid application

14

.robotsensor

General robotic sensors

Environmental, motion, and feedback sensing

15

.sensingmodule

Integrated sensing assemblies

Combined sensing devices and electronics

16

.torquesensor

Torque measurement devices

Joint and mechanism torque measurement

17

.forcesensor

Force measurement devices

Contact and load measurement

18

.forcetorque

Combined force/torque sensing devices

Ten illustrative combined force/torque sensor positions

19

.safetysensor

Safety-related sensing hardware

Presence, contact, and protective sensing

The ten force/torque sensors in the illustrative inventory are classified under .forcetorque when they are combined force-and-torque devices.

Individual force-only and torque-only products can be classified under their respective namespaces.

The .robotsensor namespace provides a general classification for robotic sensing devices. More specific namespaces provide additional distinctions where the physical product and its function justify them.

A device must not be counted multiple times merely because it has relationships with more than one functional classification.

E. Control Systems
No.

Namespace

Component classification

Humanoid application

20

.controlsystem

Complete control systems

Robot-wide control architecture

21

.robotcontroller

Robot controller hardware

Compute modules performing robot-control functions

22

.safetycontroller

Dedicated safety-related controller hardware

Independently identifiable safety-control devices

The two compute modules in the illustrative inventory may be classified under .robotcontroller when they perform robot-control functions.

Their exact classification depends on their actual product role. A general-purpose computing module should not automatically be represented as a dedicated safety controller.

A battery management system may communicate with the robot control system, but that relationship does not make the BMS a robot controller.

The .safetycontroller namespace provides a distinct classification for hardware specifically performing safety-related control functions. Its presence does not itself establish safety certification or compliance.

F. Energy, Electrical, and Power Infrastructure
No.

Namespace

Component classification

Humanoid application

23

.batterymodule

Battery assemblies and battery packs

One illustrative battery system

24

.batterycell

Individual battery cells

Individually identifiable cells where tracked

25

.powerconverter

Electrical power-conversion devices

Voltage conversion and power electronics

26

.powerdistribution

Power distribution assemblies

Distribution of electrical power

27

.circuitboard

Printed circuit boards and board assemblies

BMS circuit board and other electronic boards

28

.electricalconnector

Electrical connectors

Power, control, sensor, and communication connections

29

.cableharness

Cable and wiring harness assemblies

One illustrative wiring harness system

Battery management system classification
The illustrative BMS is an identifiable functional assembly associated with the battery system.

Its classification depends on its physical implementation:

A BMS circuit board is classified under .circuitboard.

An integrated BMS assembly can be represented through its appropriate parent assembly and component relationships.

Power-conversion components retain their .powerconverter identities.

Power-distribution components retain their .powerdistribution identities.

Battery packs and modules retain their .batterymodule identities.

Individually tracked battery cells retain their .batterycell identities.

This preserves the distinction between the battery system, battery cells, BMS electronics, and power infrastructure.

G. Vision Systems
No.

Namespace

Component classification

Humanoid application

30

.visionmodule

Integrated vision assemblies

Integrated humanoid perception systems

31

.visionsensor

Individual vision sensing devices

Vision sensors and depth-sensing devices

32

.cameramodule

Camera and camera assemblies

Twelve illustrative camera positions

The twelve illustrative cameras can be independently identified under .cameramodule.

Where an individual camera sensor or an integrated vision assembly is separately manufactured or supplied, it can retain its own identity under the corresponding namespace.

This allows camera hardware to be connected to specifications, interface requirements, firmware references, calibration records, and installed location.

H. Interaction and Tooling
No.

Namespace

Component classification

Humanoid application

33

.endeffector

End effectors, grippers, and robotic tools

Hand interaction and task-specific tooling

34

.toolchanger

Tool-changing mechanisms

Interchangeable tooling and associated interfaces

The two robotic hands are classified under .robotichand.

Their individual fingers, articulation mechanisms, sensors, actuators, and interfaces are associated through subordinate component identities and BOM relationships.

The .endeffector namespace classifies end effectors, grippers, and task-specific tools. A humanoid hand may function as an end effector, but its hand assembly identity and its constituent component identities should remain distinct.

3.1 Classification principles
The 34 namespaces are classification categories. They do not require every physical object to receive a separate namespace or an unnecessary independent registration.

Identity should reflect the actual product definition, manufacturing structure, sourcing, service, replacement, and traceability requirements.

The architecture preserves distinctions among:

Complete robot systems.

Subsystems and assemblies.

Functional component assemblies.

Independently manufactured products.

Constituent components.

Serialized physical units.

BOM lines and installation relationships.

One product may have multiple functional relationships without being counted multiple times as separate physical products.

3.2 Four distinct identity concepts
Four concepts must remain separate:

Namespace: The classification and naming environment, such as .actuator.

Registered digital name: A particular name registered within a namespace.

Component identity record: The descriptive record associating a product or physical unit with its manufacturer, part number, revision, evidence, and relationships.

Physical component: The actual manufactured object.

A registered name does not, by itself, constitute a complete product passport, prove that a physical component exists, establish product authenticity, or verify the accuracy of every associated record.

4. PITN Namespace TLD Assets and Manufacturer Acquisition
The 34 namespace categories are represented by corresponding Web3 namespace TLD assets maintained within the PITN portfolio.

These assets are not merely text labels in a document. They are registered namespace assets associated with registry and API infrastructure. PITN also maintains associated reseller interfaces for the namespaces.

The distinction between the namespace asset and its reseller interface is fundamental to the manufacturer acquisition model.

4.1 Namespace asset ownership and control
PITN identifies the 34 namespace TLD assets as PITN-owned assets administered through its namespace portfolio.

PITN's ownership and control of its namespace assets must be distinguished from the separate technical services and rules of the registry infrastructure through which those assets are registered, administered, resolved, transferred, or used.

The namespace assets are not represented in this article as ICANN-root DNS TLD delegations or as a grant of unrestricted control over the public DNS root. They are Web3 namespace TLD assets operating within their applicable registry and platform environment.

The rights conveyed in any transaction are limited to the rights PITN holds and is authorized to transfer, assign, or license under the applicable governing terms.

4.2 Registry and API relationship
The namespace assets are associated with registry/API infrastructure used for namespace administration and related operations.

PITN has used and tested its namespace administration and registration workflow through the associated API infrastructure.

This is a statement about the namespace registration and administration workflow. It must not be confused with a claim that a universal enterprise API connecting every manufacturer's ERP, PLM, MES, QMS, WMS, or CMMS system has already been deployed.

The registry/API provider's technical rules, supported operations, account controls, transfer procedures, and terms govern the operation of the namespace assets within that environment.

4.3 Reseller interfaces are optional distribution mechanisms
PITN's reseller pages provide a way to present and distribute namespace assets through a reseller-facing interface.

They are not the namespace itself.

They are not the manufacturer's component identity database.

They are not a required step in a direct manufacturer acquisition from PITN.

A manufacturer acquiring a namespace directly from PITN does not need to activate, operate, or maintain PITN's reseller page simply to use the namespace it has acquired.

The reseller interface is a separate commercial distribution channel. Direct acquisition is a separate transaction between PITN and the acquiring organization.

4.4 Direct manufacturer acquisition
A manufacturer may approach PITN directly to acquire one or more namespace assets relevant to its robotics manufacturing operations.

The direct acquisition model is:

PITN identifies the namespace asset or assets available for the proposed transaction.

The manufacturer identifies the intended operational and commercial use.

PITN and the manufacturer agree on the transaction structure.

The parties determine whether the applicable registry rules support transfer or assignment, or whether a license or other authorized arrangement is required.

The parties execute the appropriate written agreement.

Any required registry-side transfer, assignment, account association, or authorization procedure is completed.

The manufacturer configures its own naming, identity, and information workflows in accordance with the applicable platform rules.

The manufacturer uses the acquired namespace without needing to activate PITN's reseller interface.

This model allows a manufacturer to deal directly with PITN as the owner and source of the namespace asset rather than being required to operate through a reseller storefront.

4.5 Rights and operating boundaries
A direct transaction does not eliminate the rules of the underlying registry or platform.

The exact rights conveyed must be stated in the transaction documents. Depending on the governing rules and the asset's transferability, the transaction may take the form of a permitted transfer, assignment, license, or other authorized arrangement.

The manufacturer must comply with applicable registration, renewal, technical, account, security, transfer, and use requirements.

PITN does not represent that a direct transaction overrides third-party platform terms, creates rights beyond those held by PITN, or guarantees that every requested transfer mechanism is supported.

The commercial principle is straightforward:

PITN provides the namespace asset. The manufacturer may acquire it directly from PITN. The manufacturer's use is governed by the rights actually conveyed and the applicable registry and platform requirements. PITN's reseller page is not a prerequisite for that direct acquisition or use.

5. Persistent Component Identity
A persistent identity provides a common reference through which existing manufacturer and supplier identifiers can be associated.

It does not require the manufacturer to abandon its own product numbers, serial numbers, material numbers, or internal records.

The identity architecture preserves:

Manufacturer part numbers.

Internal material numbers.

Product models and revisions.

Physical serial numbers.

Production lots and batches.

Supplier identifiers and supplier SKUs.

BOM references.

Manufacturing and production records.

Quality and inspection evidence.

Installation and configuration history.

Firmware and service records.

5.1 Product definition versus physical unit
A product definition describes a manufactured product or model.

A physical-unit record describes a particular manufactured instance of that product.

For example:

Field

Product definition

Physical unit

Manufacturer

MFG-10001

MFG-10001

Model

AX1

AX1

Manufacturer part number

MFG-AX1-001

MFG-AX1-001

Revision

B

B

Serial number

Not applicable to the general product definition

000001

Production lot

Not applicable to the general product definition

LOT-2026-001

Supplier

Product may have multiple supply sources

SUP-001

Inspection

Product-level requirements may be referenced

QC-001

Installation

Not a product-definition attribute

INST-001

This separation allows multiple physical units to share a product definition without confusing their individual histories.

5.2 Manufacturer versus supplier
The manufacturer creates or controls the product definition and its manufacturer part number.

A supplier may distribute, resell, source, or deliver the product.

The supplier may assign its own SKU, catalog number, or commercial identifier.

The supplier SKU is not automatically the manufacturer's part number.

The identity architecture preserves both values and records the relationship between the manufacturer, product, supplier, and transaction.

5.3 Component identity record
A component identity record may associate:

Namespace and registered identity reference.

Manufacturer and manufacturing organization.

Supplier and supply-chain role.

Product family and model.

Manufacturer part number and revision.

Physical serial number or lot.

Technical specifications.

CAD and engineering-document references.

BOM and assembly relationships.

Quality and inspection records.

Compliance and test evidence.

Provenance and source information.

Installation and configuration records.

Firmware and service references.

Warranty and lifecycle events.

Not all information needs to be public or stored in an immutable registration. Confidential or controlled information should remain in appropriately governed source systems, with authorized references where appropriate.

6. Component Records, BOMs, and Robot Configuration
The architecture connects component identity to the complete robot configuration.

A representative hierarchy is:

ROBOT SYSTEM

└── ROBOT CONFIGURATION

    └── SUBSYSTEM

        └── ASSEMBLY

            └── BOM LINE ITEM

                └── COMPONENT

                    ├── PRODUCT DEFINITION

                    │   ├── MANUFACTURER

                    │   ├── MODEL

                    │   ├── PART NUMBER

                    │   └── REVISION

                    └── PHYSICAL UNIT

                        ├── SERIAL NUMBER

                        ├── PRODUCTION LOT

                        ├── SUPPLIER

                        ├── INSPECTION RECORDS

                        ├── INSTALLATION RECORDS

                        └── LIFECYCLE HISTORY

The hierarchy distinguishes a product from the physical unit installed in a particular robot.

A BOM establishes relationships among assemblies, positions, quantities, and component definitions or instances.

Three BOM perspectives should remain distinguishable:

As-designed: The intended engineering configuration.

As-built: The configuration actually manufactured and assembled.

As-maintained: The configuration resulting from service, repair, replacement, and maintenance events.

These records should not be silently overwritten when a component is replaced or a configuration changes.

A manufacturer should be able to identify the original component, the replacement component, the affected BOM position, and the relevant historical configuration.

7. The Registered .actuator Implementation Example
PITN's .actuator identity work provides a concrete example of applying a namespace to a robotics-related component identity.

The repository documents a successful blockchain-based registration associated with the .actuator identity example.

The documented registration details include:

Attribute

Recorded implementation detail

Namespace

.actuator

Network

Polygon

Registration result

Successful

Registration method

ERC-721 mint

Function identified in the record

bulkMintSLDWithRecords

Mint relationship

Mint from the zero address

The example identity is:

hrx1mfg10001mdlax1ser000001bom001act001sup001mtr028bat001cam004sns012ctl001frm001ts175cmwt075kgdof040usfac001qc001ce001emc001war001srv001fw001prov001reg001v001.actuator

7.1 Identifier segment breakdown
Segment

PITN-defined interpretation

hrx1

Product family HRX1

mfg10001

Manufacturer reference MFG-10001

mdlax1

Model AX1

ser000001

Physical unit serial reference 000001

bom001

BOM reference 001

act001

Actuator reference 001

sup001

Supplier reference 001

mtr028

Motor reference 028

bat001

Battery reference 001

cam004

Camera reference 004

sns012

Sensor reference 012

ctl001

Controller reference 001

frm001

Frame reference 001

ts175cm

Encoded height reference of 175 cm

wt075kg

Encoded weight reference of 75 kg

dof040

Encoded degrees-of-freedom reference of 40

us

Country code reference

fac001

Facility reference 001

qc001

Quality-control record reference 001

ce001

CE-related record reference 001

emc001

EMC-related record reference 001

war001

Warranty reference 001

srv001

Service reference 001

fw001

Firmware reference 001

prov001

Provenance reference 001

reg001

Registry reference 001

v001

PITN identifier-version reference

.actuator

Actuator namespace

These are PITN-defined identifier conventions. They are not universal industry codes.

Encoded values are references within the identifier structure. Their presence does not independently prove that a measurement was taken, that an external record exists, or that a product has been certified or inspected.

For example, ce001 is a CE-related record reference, not proof of conformity. emc001 is an EMC-related reference, not proof that testing has been completed. reg001 is a registry reference, not the registration event itself. v001 is an identifier-version reference, not a manufacturer's product revision.

7.2 What the registration demonstrates
The documented registration establishes an actual blockchain-based registration event associated with the PITN .actuator identity example.

It demonstrates the use of a namespace-based digital identity reference and a blockchain registration mechanism.

It does not, by itself, establish independent physical inspection, product authenticity, measurement accuracy, manufacturer acceptance, safety certification, or complete enterprise-system integration.

The registration is an implementation example, not a claim that every encoded value has been independently verified.

8. Product Information and Technical Attributes
A persistent identity becomes useful when it connects to accurate product and component information.

A ROBOPARTS component record may include the following technical attributes:

Information group

Examples

Product identity

Manufacturer, model, MPN, revision

Dimensions

Length, width, height, diameter, mounting envelope

Mass

Product mass and defined measurement basis

Motion

Degrees of freedom, speed, range, stroke

Mechanical performance

Torque, force, load, backlash, stiffness

Electrical

Voltage, current, power, pinout

Thermal

Operating range, cooling, heat dissipation

Mechanical interfaces

Mounting patterns, fasteners, couplings

Electrical interfaces

Connectors, pin assignments, wiring

Sensing

Sensor type, range, accuracy, resolution

Communications

Protocols, buses, data interfaces

Firmware

Firmware identification and compatibility

Environment

Temperature, ingress protection, operating conditions

Compatibility

Mechanical, electrical, thermal, control, and software requirements

Technical values must retain their source, units, applicable product revision, and verification status.

8.1 Source and verification categories
A product record should distinguish:

Manufacturer-declared.

Supplier-provided.

Independently measured.

Estimated or calculated.

Independently verified.

Unknown.

A published manufacturer specification is not the same as an independently measured result.

A value without a reliable source should remain unknown rather than being silently assumed.

8.2 Compatibility
Compatibility should be evaluated against actual requirements.

Relevant dimensions include mechanical mounting, electrical characteristics, thermal behavior, communication protocol, controller support, firmware, load, performance, and operating environment.

A useful status model includes:

Verified.

Conditional.

Proposed.

Unknown.

Incompatible.

Missing information is not evidence of compatibility.

A shared namespace or a common BOM does not establish that two components can safely or correctly operate together.

9. Evidence, Provenance, and Lifecycle Continuity
A component identity should connect to the evidence that describes the product and its history.

Evidence may include:

Technical specifications.

Datasheets.

Drawings and CAD references.

Manufacturer manuals.

Inspection records.

Quality-management records.

Compliance documentation.

Test reports.

Supplier declarations.

Production records.

Warranty records.

Firmware records.

Service and maintenance records.

Provenance information.

The authoritative source document should remain controlled by its owner. The identity architecture can associate the document with the relevant product, revision, physical unit, or event without requiring confidential documents to be placed in a public immutable record.

9.1 Lifecycle sequence
A component lifecycle may include:

Product design and revision.

Manufacturer and supplier identification.

Production and lot assignment.

Receiving and inspection.

Component identity association.

BOM assignment.

Assembly and installation.

Robot configuration.

Operation.

Fault or incident.

Maintenance and repair.

Removal and replacement.

Recall or corrective action.

Retirement.

Recovery, refurbishment, reuse, or recycling.

Each material event should preserve its source, timestamp, authorization, affected identity, and supporting evidence.

9.2 Provenance and integrity
Provenance records should identify where information originated, who supplied it, when it was recorded, and what verification status applies.

Cryptographic hashes and digital signatures can support integrity and change detection. Blockchain registration can provide evidence of a registration event or an associated integrity reference.

Neither a hash nor a blockchain transaction proves that the underlying information is true or that a physical component has been independently inspected.

10. Manufacturer System Interoperability
PITN and ROBOPARTS.ai are intended to complement existing manufacturer systems.

They do not require a manufacturer to replace its ERP, PLM, MES, CAD, PDM, QMS, WMS, CMMS, supplier systems, or robot-control environment.

10.1 System relationships
Existing system

Information relationship

ERP

Supplier, purchasing, inventory, and commercial records

PLM

Product structures, engineering revisions, and lifecycle records

MES

Production execution and manufacturing records

CAD

Component geometry and assembly references

PDM

Engineering files and document revisions

QMS

Quality information and supporting evidence

WMS

Warehouse, stock, and inventory-location records

CMMS/EAM

Maintenance, service, and equipment records

Supplier systems

Manufacturer and supplier product information

Robotics systems

Robot identity, configuration, installed components, and operating relationships

The manufacturer's original systems remain authoritative for their respective records. PITN provides a common identity reference through which authorized information can be associated and retrieved.

10.2 Example identifier mappings
Existing manufacturer identifier or record

PITN relationship

ERP material number

Product or external identifier association

Manufacturer part number

Manufacturer product identity

Manufacturer organization ID

Manufacturer identity

Supplier number

Supplier organization identity

Supplier SKU

Supplier-specific commercial identifier

PLM item

Product identity

Engineering revision

Product revision

Engineering BOM

BOM relationship

MES serial number

Physical-unit identity

Production lot

Lot relationship

QMS inspection

Quality evidence

CAD drawing number

Document reference

CMMS service event

Lifecycle event

The mapping preserves the original source identifiers. It does not require a manufacturer to replace them with PITN identifiers.

10.3 Integration mechanisms
Depending on the target environment, integration may use:

REST or other web APIs.

Webhooks and event subscriptions.

Scheduled data exchange.

Controlled CSV, JSON, or XML import/export.

Database views or queries.

Enterprise integration middleware.

Message queues and event-driven workflows.

Authorized document references.

Assisted or manual registration for an initial pilot.

A practical first implementation can begin with read-only identity resolution and authorized retrieval.

Writeback to manufacturer systems should occur only under explicit authorization and agreed data-governance rules.

A manufacturer integration must define authentication, authorization, schemas, field mappings, identity resolution, error handling, duplicate handling, versioning, synchronization, audit, retention, and revocation.

System-agnostic architecture does not mean automatic zero-configuration interoperability with every proprietary or legacy application.

11. Physical-to-Digital Binding and Identity Resolution
A digital identity must be associated with the intended physical component.

Potential physical binding methods include:

QR codes.

NFC tags.

RFID tags.

Manufacturer serial labels.

Approved machine-readable markings.

Secure embedded identifiers.

Other manufacturer-approved identification methods.

A representative workflow is:

Identify the physical component.

Read its approved physical identifier.

Resolve the associated namespace and registered name.

Retrieve the manufacturer and product identity.

Resolve the part number and revision.

Identify the serial number or lot, where applicable.

Retrieve the associated BOM and assembly relationships.

Retrieve authorized technical and evidence records.

Display source, revision, and verification status.

Retrieve applicable installation and lifecycle information.

A QR code or label is a means of identifying or resolving a reference. It does not, by itself, prove that the label is original, that it has not been copied, or that the object carrying it is authentic.

Higher-assurance applications may require tamper-evident markings, secure electronic identifiers, cryptographic challenge-response, trusted manufacturing processes, or independent inspection.

12. Blockchain and Digital Registration Boundaries
Blockchain-based registration can support persistent digital naming and selected integrity or provenance references.

It does not automatically establish:

Physical existence.

Physical authenticity.

Product quality.

Specification accuracy.

Supplier authorization.

BOM completeness.

Compatibility.

Regulatory conformity.

Safety certification.

Manufacturer acceptance.

Production readiness.

A successful namespace registration demonstrates the registration event and the digital identity reference associated with it.

A namespace TLD is a digital naming and classification asset. A registered name within it is a digital reference. A component record is descriptive information. The physical component remains the actual manufactured object.

These distinctions are essential to avoid confusing digital registration with physical verification.

Confidential engineering records, supplier pricing, controlled drawings, personal information, and other sensitive data should remain in appropriately controlled systems unless a separate legal and technical assessment authorizes another treatment.

13. Existing PITN Evidence and Its Technical Meaning
The ROBOPARTS.ai repository contains a body of technical documentation addressing the 34-namespace architecture, component identity, BOM relationships, blockchain namespace architecture, lifecycle traceability, manufacturer integration, and implementation requirements.

The evidence should be evaluated by category rather than treating every document, registration, or demonstration as proof of the same thing.

Evidence area

What it establishes

What it does not automatically establish

34-namespace specification

A defined classification architecture across eight principal areas

Universal adoption or manufacturer acceptance

Namespace TLD portfolio

PITN's namespace asset framework and associated namespace categories

ICANN-root DNS delegation or rights beyond applicable registry terms

Registry/API workflow

PITN's use and testing of namespace registration and administration operations

A universal enterprise integration API

.actuator registration

A documented successful blockchain registration example

Physical inspection or product certification

Structured identifier

A concrete example of component-related identity information

Independent verification of every encoded value

Identity and BOM architecture

Documented relationships among products, units, assemblies, and robot configurations

Complete population of every manufacturer's actual BOM

Public passport demonstrations

A presentation and retrieval approach for identity information

Live verification of every physical component

Manufacturer integration documentation

A system-mapping and implementation framework

Completed connection to every manufacturer's ERP, PLM, MES, QMS, WMS, or CMMS

API and data-model specifications

Defined software and integration requirements

A fully deployed production service unless supported by deployment and test evidence

Manufacturer acceptance framework

Defined tests and acceptance criteria

Manufacturer approval before those tests are executed and accepted

13.1 Existing namespace and identity implementation
PITN's .actuator identity work is documented as an existing implementation example.

The 34-namespace architecture document states that the associated PITN identity and implementation workflow has been used and tested within the PITN framework.

The successful registration example provides a concrete record of the namespace-based registration approach.

The scope of this evidence is the PITN identity and registration workflow. It should not be expanded into a claim that every external manufacturer system has already been connected or that every manufacturer-specific workflow has been accepted.

13.2 Factory01 passport and identity demonstration
The Factory01 passport and related scanning demonstrations provide public reference points for machine-level identity presentation and retrieval.

They demonstrate the passport concept and the relationship between a machine identity and associated information.

They should not be represented as live blockchain verification of a physical robot merely because a public passport or Web3 identity reference is available.

A Web3 domain or namespace registration is not the same thing as physical-product verification.

13.3 Software, API, and database boundaries
The repository contains software architecture, data-model documentation, historical software implementation material, and API/database implementation specifications.

These materials should be evaluated separately.

The current public repository does not establish a universal production API that is already connected to every manufacturer system. Historical source code, specifications, unit tests, and deployment evidence must be identified by their actual scope and date.

Where an API or software function has been tested, the claim should identify the tested application, endpoint or function, test environment, execution record, and result.

A test of namespace administration or identity resolution is not automatically a test of a manufacturer ERP integration, a complete production database, or a physical robot.

The distinction does not invalidate the architecture. It ensures that the evidence is attributed to the capability actually tested.

14. Manufacturer Implementation: Practical Operating Sequence
A manufacturer can begin with one namespace and one component rather than attempting to integrate an entire enterprise environment at once.

A practical sequence is:

Step 1 — Select a component
Choose a component or assembly relevant to the manufacturer's actual product structure.

Identify its manufacturer, family, model, MPN, revision, serial or lot, supplier, BOM position, and available documentation.

Step 2 — Select or acquire the namespace
Determine the appropriate PITN namespace category.

If the manufacturer intends to control the namespace directly, it can discuss direct acquisition with PITN. The transaction must specify the rights conveyed and comply with the applicable registry and platform requirements.

The manufacturer does not need to activate PITN's reseller page merely to complete a direct acquisition.

Step 3 — Establish the identity association
Associate the namespace identity reference with the manufacturer's authoritative product or component record.

Preserve the original manufacturer part number, internal material number, revision, and serial identifiers.

Step 4 — Map authoritative records
Identify the source systems that hold the relevant product, BOM, quality, inventory, and lifecycle records.

Define which system remains authoritative for each data category.

Step 5 — Begin with read-only resolution
Resolve the identity and retrieve permitted information without initially changing the manufacturer's source records.

Confirm that the correct product, revision, physical unit, and BOM relationship are returned.

Step 6 — Bind the physical component
Select an approved QR, NFC, RFID, serial-label, or other identification method.

Test the physical-to-digital resolution workflow.

Step 7 — Validate lifecycle relationships
Record installation, maintenance, removal, replacement, or other agreed events without overwriting historical records.

Step 8 — Complete acceptance testing
Execute the agreed test cases using actual manufacturer records and the selected operating environment.

Document results, defects, limitations, and acceptance decisions.

A successful scoped pilot demonstrates the tested workflow within that scope. It does not automatically establish compatibility with every other system or production readiness across the manufacturer's entire operation.

15. Manufacturer Acceptance Tests
A manufacturer pilot should use defined, repeatable acceptance tests.

Test ID

Test

Acceptance objective

AT-001

Identity uniqueness

Confirm that the selected identity resolves to the intended entity without unintended duplication

AT-002

Namespace resolution

Confirm that the registered identity resolves to the correct namespace

AT-003

Manufacturer mapping

Resolve the correct manufacturer record

AT-004

Product mapping

Resolve model, MPN, and revision without conflating product and physical unit

AT-005

Physical-unit mapping

Resolve the intended serial number or lot

AT-006

Supplier mapping

Preserve the supplier relationship and supplier-specific identifier

AT-007

BOM relationship

Resolve the correct parent assembly and BOM position

AT-008

Technical information

Retrieve the permitted technical information and its source

AT-009

Evidence retrieval

Retrieve permitted evidence and preserve its revision or provenance

AT-010

Authorization

Confirm that users and connected systems receive only permitted information

AT-011

Record integrity

Detect unintended changes or inconsistencies

AT-012

Revision handling

Preserve product and engineering revision distinctions

AT-013

Lifecycle update

Record an agreed lifecycle event without erasing history

AT-014

Interoperability

Resolve the identity through the selected manufacturer interface or integration method

AT-015

Auditability

Preserve an attributable record of the tested operations and results

Each test should record:

Test ID.

Environment.

Software or configuration version.

Input data.

Expected result.

Observed result.

Pass/fail status.

Supporting evidence.

Reviewer or tester.

Execution date.

Corrective action, where required.

A test is passed only when the actual result satisfies the defined acceptance condition.

16. Technical Implementation Deliverables
A manufacturer-specific implementation may require the following deliverables:

Manufacturer data dictionary.

Namespace and identity mapping specification.

Product and physical-unit data model.

Entity and relationship model.

BOM mapping specification.

API or data-exchange interface specification.

Authentication and authorization model.

Physical binding procedure.

Identity resolution workflow.

Lifecycle event model.

Evidence and provenance model.

Acceptance test specification.

Test results and evidence package.

Deployment and configuration documentation.

Operational handover documentation.

These deliverables define the work required for a controlled implementation. Their inclusion in this article does not imply that every manufacturer-specific adapter, integration, or deployment has already been completed.

The parties should agree on scope, responsibilities, data ownership, access rights, security, implementation deliverables, acceptance criteria, and handover before deployment.

17. Performance, Scalability, and Operational Evaluation
A manufacturer evaluating an implementation should measure the performance of the actual configured environment.

Relevant evaluation areas include:

Identity-resolution response time.

Component-record retrieval time.

Evidence retrieval time.

Synchronization latency.

Concurrent user and system access.

Identity and record volume.

BOM complexity.

Lifecycle-event volume.

API availability.

Error rates and retry behavior.

Audit-record completeness.

Authorization performance.

Backup and recovery.

Operational monitoring.

Performance claims should be based on measured results under a documented test configuration.

The fact that the identity architecture is system-agnostic does not, by itself, prove a particular response time, transaction rate, or production-scale capacity.

A pilot can establish a baseline and provide measurable evidence for a larger deployment decision.

18. Information and Operational Value
The intended value of PITN and ROBOPARTS.ai is to make component identity and associated information easier to connect and retrieve throughout the manufacturing lifecycle.

Capability

Potential operational value

Persistent component identity

Reduce ambiguity among manufacturer, supplier, and internal identifiers

Supplier relationships

Distinguish manufacturers, distributors, and supply sources

BOM traceability

Connect a component to its parent assembly and robot configuration

Engineering revisions

Identify the applicable product and revision

Maintenance history

Associate service events with the correct physical unit

Replacement records

Preserve the identity and history of removed and replacement components

Quality evidence

Connect inspection and quality records to the relevant product or unit

Lifecycle continuity

Retain dated relationships across production, operation, service, and retirement

Recovery and reuse

Associate recovered components with their existing identity and documented condition

Robotics applications

Provide structured component information to authorized downstream systems

These are potential benefits, not guaranteed savings or outcomes.

A manufacturer can measure value by comparing its existing workflow with a defined pilot.

Useful baseline measures include:

Time required to identify a component.

Time required to retrieve its technical records.

Time required to resolve a BOM relationship.

Time required to confirm the applicable revision.

Time required to reconstruct service or replacement history.

Number of duplicate or conflicting component records.

Time required to reconcile manufacturer and supplier identifiers.

Actual savings depend on the manufacturer's data quality, existing systems, supplier participation, implementation, and workflow validation.

19. Research and Peer-Review Questions
This article is presented for technical examination and independent peer review.

The following questions are intended to invite substantive criticism and improve the architecture.

Identity and namespace architecture
Are the distinctions among namespace, registered digital name, product identity, physical-unit identity, and machine identity sufficiently precise?

Are the 34 namespace categories useful and sufficiently distinct for robotics manufacturing?

Are the boundaries between complete assemblies and constituent components correctly defined?

What additional namespace governance, uniqueness, succession, or correction mechanisms should be considered?

How should namespace asset ownership, direct acquisition, transfer, assignment, and licensing be represented in manufacturer agreements?

Product, component, and BOM structure
Does the proposed product-versus-physical-unit distinction preserve manufacturer identifiers correctly?

Is the hierarchical BOM model sufficient for complex humanoid robot assemblies?

How should as-designed, as-built, and as-maintained configurations be reconciled?

What is the most effective method for preserving the relationship between a component and its manufacturer part number across multiple suppliers?

How should serial numbers, lots, batches, and replacement units be handled when source records are incomplete or inconsistent?

Interoperability and integration
What is the smallest useful integration contract for a manufacturer pilot?

Which manufacturer systems should be integrated first?

What mapping and reconciliation rules are necessary when multiple ERP, PLM, MES, or supplier systems contain different identifiers for the same product?

How should confidential manufacturer information and supplier pricing be protected?

Is read-only identity resolution the appropriate initial integration approach?

What authentication, authorization, audit, and revocation controls are required?

Evidence and verification
What evidence is required before a manufacturer or supplier claim should be treated as verified?

How should physical identity binding be strengthened against copied or substituted labels?

What distinctions should be maintained between blockchain registration, digital identity, physical verification, and product certification?

What acceptance tests are necessary to demonstrate reliable BOM, installation, replacement, and recall discovery?

Implementation and adoption
What evidence is required before a manufacturer-specific implementation can be considered production-ready?

Which performance and scalability measurements should be mandatory?

What would constitute sufficient independent validation of the architecture?

Which initial manufacturer use case would provide the strongest practical evidence of value?

How should the architecture support component recovery, refurbishment, reuse, and recycling without losing historical identity?

Peer review should distinguish the architecture, existing registration evidence, tested workflows, proposed integrations, and manufacturer-specific implementation requirements.

20. Limitations and Remaining Technical Work
The architecture provides a shared namespace and identity foundation. A manufacturer-specific implementation still requires work appropriate to the selected environment.

Potential requirements include:

Manufacturer data mapping.

System-specific adapters.

Authentication and authorization.

Physical identity binding.

Identity resolution and duplicate handling.

Synchronization and conflict resolution.

Schema and revision governance.

Supplier identity governance.

BOM population and configuration history.

Lifecycle event implementation.

Security and resilience testing.

Performance and scalability testing.

Manufacturer acceptance testing.

Deployment and handover.

A documented data model or API specification is not automatically a deployed production service.

A historical software implementation or successful test of one function does not establish that every proposed module or manufacturer integration is complete.

Likewise, a namespace registration does not establish physical verification, product certification, safety compliance, or manufacturer acceptance.

These limitations define the boundary between the existing PITN identity and namespace foundation and the work required for a particular manufacturer's operational environment. They do not require the manufacturer to reinvent the underlying identity architecture.

The appropriate implementation approach is to select a defined component, namespace, source record, BOM relationship, and workflow, then validate the integration through agreed acceptance tests.

21. Conclusion
POWER IN THE NUMBERS establishes a shared identity and namespace foundation intended to connect physical components to the information that already describes them.

Its robotics manufacturing classification architecture comprises 34 namespace categories across eight principal areas:

Core robot systems and assemblies.

Joint, motion, and kinematic components.

Mechanical components.

Sensors and perception.

Control systems.

Energy, electrical, and power infrastructure.

Vision systems.

Interaction and tooling.

The 34 categories are represented by PITN's corresponding Web3 namespace TLD assets. PITN maintains these assets as part of its portfolio, with associated registry/API infrastructure and reseller interfaces.

The reseller interfaces are optional distribution mechanisms. A manufacturer may acquire a namespace directly from PITN through a separately agreed transaction and use it subject to the applicable registry, platform, transfer, assignment, licensing, and use requirements. Direct acquisition does not require the manufacturer to activate or operate PITN's reseller page.

ROBOPARTS.ai applies the shared identity foundation to manufacturer part numbers, product definitions, physical units, assemblies, BOMs, technical information, evidence, and lifecycle relationships.

The architecture preserves the manufacturer's existing identifiers and authoritative systems. It is intended to complement ERP, PLM, MES, CAD, PDM, QMS, WMS, CMMS, supplier platforms, and robotics applications rather than replace them.

The documented .actuator registration provides an implementation example of PITN's namespace-based identity approach. The associated repository documentation describes the 34-category architecture, identity model, BOM relationships, manufacturer integration framework, and evidence requirements.

The scope of every implementation and test claim must remain tied to its actual evidence. Namespace registration, identity workflow testing, software testing, physical verification, manufacturer integration, and production acceptance are separate matters.

The next practical step is to work with a manufacturer to select the relevant namespace assets, agree on direct acquisition or another authorized rights arrangement, map one real component, associate its authoritative manufacturer record, connect one BOM relationship, and validate the identity and retrieval workflow.

The governing principle is:

CONNECT THE PHYSICAL COMPONENT TO THE INFORMATION THAT ALREADY DESCRIBES IT.

PITN provides the shared namespace and identity foundation. ROBOPARTS.ai applies it to the physical components, product records, assemblies, and BOMs that make up robotic systems. Manufacturers retain authority over their own products and records while gaining a common identity reference through which authorized information can be connected.

22. Primary References and Project Resources
The following resources provide project, architecture, and supporting technical context.

PITN and ROBOPARTS
POWER IN THE NUMBERS: https://powerinthenumbers.ai/

ROBOPARTS.ai: https://roboparts.ai/

ROBOPARTS.ai GitHub repository: https://github.com/PITN374/ROBOPARTS.ai

PITN GitHub account: https://github.com/PITN374

PITN public demonstration: https://pitn.ai/#demo

Identity demonstration: https://powerinthenumbers.ai/identity#scan

Factory01 passport demonstration: https://powerinthenumbers.ai/passport/factory01

HUMANOIDS.select: https://humanoids.select/

Repository technical references
34-Namespace Component Identity and Humanoid Parts Economy:
https://github.com/PITN374/ROBOPARTS.ai/blob/main/PITN_34_NAMESPACE_COMPONENT_IDENTITY_AND_HUMANOID_PARTS_ECONOMY.md

Persistent Component Identity and Interoperable Robotics Infrastructure:
https://github.com/PITN374/ROBOPARTS.ai/blob/main/PITN_Persistent_Component_Identity_Interoperable_Robotics_Infrastructure_Peer_Review_Release_2026-12-11.md

Manufacturer-Controlled Blockchain Component Identity and Traceability:
https://github.com/PITN374/ROBOPARTS.ai/blob/main/PITN_MANUFACTURER_CONTROLLED_BLOCKCHAIN_COMPONENT_IDENTITY_AND_TRACEABILITY_2026-12-11.md

Physical Identity, Evidence, and Lifecycle Traceability:
https://github.com/PITN374/ROBOPARTS.ai/blob/main/PITN_PHYSICAL_IDENTITY_EVIDENCE_AND_LIFECYCLE_TRACEABILITY.md

ROBOPARTS Evidence Validation and Development Roadmap:
https://github.com/PITN374/ROBOPARTS.ai/blob/main/ROBOPARTS_EVIDENCE_VALIDATION_AND_DEVELOPMENT_ROADMAP.txt

ROBOPARTS Data Model:
https://github.com/PITN374/ROBOPARTS.ai/blob/main/ROBOPARTS_DATA_MODEL.txt

ROBOPARTS Software Architecture:
https://github.com/PITN374/ROBOPARTS.ai/blob/main/ROBOPARTS_SOFTWARE.txt

PITN Blockchain Namespace Architecture:
https://github.com/PITN374/ROBOPARTS.ai/blob/main/PITN_BLOCKCHAIN_NAMESPACE_ARCHITECTURE.md

Published research and technical records
Beyond the Machine: https://doi.org/10.5281/zenodo.24168975

Information Costs: https://doi.org/10.5281/zenodo.24201308

Persistent Component Identity and Robotics Infrastructure: https://doi.org/10.5281/zenodo.24349934

Technical Architecture, Implementation Contract, Evidence Assessment, and Peer-Review Protocol: https://doi.org/10.5281/zenodo.24374150

These references provide project and research context. Each source should be evaluated according to its own stated scope, date, implementation status, and evidence.

23. Authorship, Ownership, and Intellectual Property
Author: Aaron Bailot
Founder and Sole Owner: POWER IN THE NUMBERS (PITN)
Organization: POWER IN THE NUMBERS, LLC
Primary Project: ROBOPARTS.ai
ORCID: 0009-0006-2810-6829

Aaron Bailot is the founder and sole owner of POWER IN THE NUMBERS, LLC and the originating author of the PITN architecture and associated original project materials.

The PITN architecture, original documentation, namespace classification framework, identity structures, and associated original intellectual property identified as PITN-owned are retained by POWER IN THE NUMBERS, LLC, subject to separately identified third-party rights, applicable platform terms, and governing agreements.

23.1 Namespace asset ownership
The 34 namespace TLD assets described in this article are identified as PITN-owned assets maintained within the PITN namespace portfolio.

Their administration, registration, transfer, assignment, licensing, and use remain subject to the applicable registry and platform rules and the rights actually held by PITN.

A manufacturer acquiring a namespace directly from PITN receives only the rights expressly conveyed through the applicable written transaction and any required registry-side procedure.

Nothing in this article represents that PITN can transfer rights that it does not hold or override the governing terms of third-party registry infrastructure.

23.2 Reservation of rights
All Rights Reserved — Aaron Bailot / POWER IN THE NUMBERS (PITN).

Publication, peer review, technical discussion, reference, evaluation, or participation does not transfer ownership or create participant ownership in PITN intellectual property or namespace assets.

No commercial implementation, deployment, sublicensing, redistribution of proprietary materials, or commercial derivative-use rights are granted merely through publication or public repository availability.

Commercial implementation, namespace acquisition, licensing, deployment, integration, or other commercial arrangements involving PITN-owned intellectual property or namespace assets require a separate written agreement with POWER IN THE NUMBERS, LLC and, where applicable, completion of the required registry or platform procedures.

23.3 Third-party rights
Third-party technologies, platforms, registries, standards, trademarks, products, software, and independently owned intellectual property remain the property of their respective rights holders and are subject to their own applicable terms and licenses.

Reference to a third-party technology or platform does not imply endorsement, partnership, certification, sponsorship, or affiliation.

No patent registration or patent protection is asserted by this article.

23.4 Publication and contact
Aaron Bailot
Founder and Sole Owner
POWER IN THE NUMBERS, LLC
POWER IN THE NUMBERS (PITN)
Primary Project: ROBOPARTS.ai
Website: https://powerinthenumbers.ai/
Project: https://roboparts.ai/
Email: powerinthenumbers@pitn.ai
ORCID: https://orcid.org/0009-0006-2810-6829

All Rights Reserved — Aaron Bailot / POWER IN THE NUMBERS (PITN).
