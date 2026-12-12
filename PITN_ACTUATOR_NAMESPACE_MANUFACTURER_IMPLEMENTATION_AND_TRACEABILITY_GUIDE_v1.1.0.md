# .ACTUATOR — UNIVERSAL PRODUCT REGISTRATION AND BLOCKCHAIN IDENTITY
## PITN_ACTUATOR_NAMESPACE_MANUFACTURER_IMPLEMENTATION_AND_TRACEABILITY_GUIDE_v1.1.0.md

**Architecture Owner:** POWER IN THE NUMBERS (PITN)  
**Physical Component Identity and BOM Application:** ROBOPARTS.ai  
**Namespace:** `.actuator`  
**Author:** Aaron Bailot  
**ORCID:** 0009-0006-2810-6829  
**Document Version:** 1.0.0  
**Date:** December 11, 2026

**REGISTER ONCE. LINK EVERYTHING. REDUCE DUPLICATION. VERIFY EVERYWHERE.**

---

# 1. WHAT THE .ACTUATOR FRAMEWORK DOES

`.actuator` provides a namespace-based product identity and information-linking framework.

Its purpose is to establish a persistent digital identity reference for a manufactured product or component and connect that identity to the information describing it throughout its lifecycle.

The framework addresses a fundamental manufacturing information problem:

A physical product is described by many separate records maintained by different organizations and systems.

For example, one humanoid robot may have:

- A manufacturer product number.
- A model designation.
- A unique serial number.
- A product revision.
- A bill of materials.
- Hundreds or thousands of constituent components.
- Multiple component manufacturers.
- Multiple suppliers and distributors.
- Technical specifications.
- Quality inspection records.
- Certification-related documents.
- Manufacturing and facility records.
- Firmware and software references.
- Warranty and service information.
- Maintenance and replacement history.
- Ownership and distribution records.

These records are often distributed across manufacturer databases, ERP systems, PLM systems, MES environments, supplier systems, document repositories, and service platforms.

The PITN architecture establishes a common identity reference through which these records can be associated.

Instead of treating each record as an isolated information item, the product identity becomes the central reference connecting the relevant information.

The operating principle is:

**One persistent identity → Multiple connected records → Multiple authorized participants → Continuous lifecycle information.**

The `.actuator` namespace is the identity layer. The associated information records provide the detailed product and component information.

---

# 2. THE ACTUAL PITN REGISTERED IDENTIFIER

The following is the exact PITN identifier used in the documented robotics identity example:

```text
hrx1mfg10001mdlax1ser000001bom001act001sup001mtr028bat001cam004sns012ctl001frm001ts175cmwt075kgdof040usfac001qc001ce001emc001war001srv001fw001prov001reg001v001.actuator
```

This is a compact, concatenated identity structure.

It contains 27 PITN-defined information segments followed by the `.actuator` namespace.

The identifier brings multiple categories of product and manufacturing information into one structured reference.

It is important to understand what this achieves:

- The identifier provides a common reference.
- The segments identify categories or references associated with the product.
- The associated records contain the detailed information.
- The manufacturer's original identifiers remain preserved.
- The blockchain registration establishes a verifiable registration reference.
- Subsequent authorized information updates can be associated with the same identity through versioned records and evidence references.

The identifier is not a replacement for the full product database, engineering BOM, manufacturer serial-number system, or technical document repository.

It connects them.

---

# 3. COMPLETE IDENTIFIER BREAKDOWN

## 3.1 The 27 identity segments

| No. | Exact segment | Expanded reference | Information represented |
|---:|---|---|---|
| 1 | `hrx1` | Product-family reference | Humanoid robotics product-family classification |
| 2 | `mfg10001` | Manufacturer 10001 | Manufacturer identity reference |
| 3 | `mdlax1` | Model AX1 | Manufacturer model reference |
| 4 | `ser000001` | Serial 000001 | Physical product or unit serial reference |
| 5 | `bom001` | BOM 001 | Bill of Materials reference |
| 6 | `act001` | Actuator 001 | Actuator assembly or component reference |
| 7 | `sup001` | Supplier 001 | Supplier identity reference |
| 8 | `mtr028` | Motor 028 | Motor component reference |
| 9 | `bat001` | Battery 001 | Battery system or module reference |
| 10 | `cam004` | Camera 004 | Camera component reference |
| 11 | `sns012` | Sensor 012 | Sensor component reference |
| 12 | `ctl001` | Controller 001 | Controller reference |
| 13 | `frm001` | Frame 001 | Frame or structural assembly reference |
| 14 | `ts175cm` | Height 175 cm | Encoded height value |
| 15 | `wt075kg` | Weight 75 kg | Encoded weight value |
| 16 | `dof040` | Degrees of freedom 40 | Encoded DoF value |
| 17 | `us` | United States | Country association, subject to defined mapping |
| 18 | `fac001` | Facility 001 | Facility reference |
| 19 | `qc001` | Quality control 001 | Quality-control record reference |
| 20 | `ce001` | CE 001 | CE-related documentation reference |
| 21 | `emc001` | EMC 001 | Electromagnetic compatibility documentation reference |
| 22 | `war001` | Warranty 001 | Warranty record reference |
| 23 | `srv001` | Service 001 | Service record reference |
| 24 | `fw001` | Firmware 001 | Firmware record reference |
| 25 | `prov001` | Provenance 001 | Provenance record reference |
| 26 | `reg001` | Registry 001 | Registry reference |
| 27 | `v001` | Version 001 | Identifier-format version reference |
| — | `.actuator` | PITN namespace | Namespace under which the identity is registered |

The segment interpretations are PITN-defined conventions. They are not universal industry codes.

The manufacturer must map the references to its authoritative records.

## 3.2 Why the segments are concatenated

The structure allows the identity to remain compact while carrying recognizable references to multiple information categories.

For example:

```text
mfg10001mdlax1ser000001
```

Can be read as:

```text
mfg10001
mdlax1
ser000001
```

Which identifies:

```text
Manufacturer reference
Model reference
Serial/unit reference
```

Likewise:

```text
bom001act001sup001mtr028
```

Can be read as:

```text
bom001
act001
sup001
mtr028
```

Which identifies:

```text
BOM reference
Actuator reference
Supplier reference
Motor reference
```

The identifier therefore provides a compact way of expressing a structured product identity.

The boundaries are defined by the PITN identifier convention. A consuming system should parse the identifier using the defined schema rather than guessing boundaries from arbitrary character positions.

## 3.3 Important distinction: reference versus complete information

For example:

`mfg10001`

Does not contain the manufacturer's complete legal name, address, registration documents, technical contacts, and facility information.

It provides the manufacturer reference.

The associated manufacturer record can contain:

```text
Manufacturer ID: MFG-10001
Legal company name: Manufacturer-provided
Company registration: Manufacturer-provided
Country: Manufacturer-provided
Website: Manufacturer-provided
Primary facility: FAC-001
Technical contact: Authorized record
Supplier relationships: Linked records
Verification status: Evidence-dependent
```

The same principle applies to every reference in the identifier.

The identifier provides the connection point. The detailed information resides in the associated records.

---

# 4. WHAT EACH PART OF THE IDENTIFIER CONNECTS TO

## 4.1 Product family — `hrx1`

The first segment establishes the product-family reference.

It can be associated with a product-family record containing:

- Product-family name.
- Product category.
- Robotics platform.
- Product description.
- Applicable product types.
- Product-family revision.
- Associated manufacturer.
- Related product models.

Example:

```text
Product Family Reference: HRX1
Product Category: Humanoid Robotics
Product Family: Manufacturer-defined
Manufacturer: MFG-10001
Product Model: AX1
```

The product-family reference is not a substitute for the manufacturer's official model designation.

The manufacturer remains the authoritative source for its product-family and model definitions.

## 4.2 Manufacturer — `mfg10001`

This segment connects the identity to the manufacturer record.

The manufacturer record can contain:

| Field | Information |
|---|---|
| Manufacturer ID | MFG-10001 |
| Legal company name | Manufacturer-provided |
| Registered address | Manufacturer-provided |
| Country | Manufacturer-provided |
| Website | Manufacturer-provided |
| Company registration | Supporting reference |
| Manufacturing facilities | Linked facility records |
| Product families | Linked product records |
| Technical contacts | Authorized contact records |
| Supplier relationships | Linked supplier records |
| Verification status | Evidence-dependent |

The manufacturer identity can be reused across multiple product registrations.

A manufacturer does not need to create a completely unrelated identity record for every product it manufactures.

Its product registrations can reference the same manufacturer identity.

## 4.3 Model — `mdlax1`

This segment connects the identity to the specific product model.

Example:

```text
Model Reference: MDL-AX1
Manufacturer: MFG-10001
Product Family: HRX1
Model Designation: AX1
Model Revision: Manufacturer-defined
Product Description: Manufacturer-provided
Technical Documentation: Linked records
```

The model record can connect:

- Product specifications.
- Engineering drawings.
- Product revisions.
- Technical datasheets.
- Product images.
- Manufacturing documentation.
- Approved configurations.
- Associated BOMs.

The model identifies the product design or commercial model, not necessarily one individual physical robot.

## 4.4 Serial number — `ser000001`

This segment provides the serial/unit reference.

The distinction between a model and a physical unit is critical.

For example:

```text
Manufacturer: MFG-10001
Model: AX1
Serial Number: 000001
```

The model may describe thousands of manufactured units.

The serial number identifies an individual unit within the manufacturer's serial-number system, provided the manufacturer maps this reference to its actual serial record.

The physical unit record can contain:

- Manufacturer serial number.
- Manufacturing date.
- Manufacturing lot.
- Production facility.
- Product revision.
- Inspection status.
- Original configuration.
- Current configuration.
- Ownership and distribution events.
- Warranty registration.
- Maintenance history.
- Replacement history.

The serial number must remain distinct from the product model.

A replacement actuator does not create a new humanoid robot model or a new robot identity.

It creates a component replacement event associated with the existing robot identity.

## 4.5 Bill of Materials — `bom001`

This segment connects the master product identity to a BOM record.

The BOM describes what makes up the product.

For a humanoid robot, this can include:

```text
HUMANOID ROBOT
|
+-- Head Assembly
|   +-- Cameras
|   +-- Vision Sensors
|   +-- Compute Modules
|
+-- Torso Assembly
|   +-- Frame
|   +-- Battery System
|   +-- Power Distribution
|   +-- Control Electronics
|
+-- Left Arm Assembly
|   +-- Shoulder Joint
|   +-- Elbow Joint
|   +-- Wrist Joint
|   +-- Actuators
|   +-- Motors
|   +-- Reducers
|   +-- Encoders
|
+-- Right Arm Assembly
|
+-- Left Leg Assembly
|
+-- Right Leg Assembly
|
+-- Left Hand Assembly
|   +-- Finger Mechanisms
|   +-- Finger Actuators
|   +-- Sensors
|
+-- Right Hand Assembly
```

Each BOM position can connect to:

- Component identity.
- Manufacturer.
- Manufacturer part number.
- Product model.
- Product revision.
- Required quantity.
- Parent assembly.
- Installation location.
- Supplier.
- Technical documentation.
- Compatibility information.
- Quality records.

### Why this matters

The BOM is not merely a list of product names.

It is the hierarchical structure that explains how the physical robot is assembled.

A motor may belong to an actuator.

An actuator may belong to a joint.

A joint may belong to an arm.

An arm may belong to the complete humanoid.

The identity framework preserves these relationships.

The manufacturer can therefore move from the complete robot identity down to an individual component and back again.

---

# 5. COMPONENT-LEVEL IDENTITY

The master identity can connect multiple component identities.

For example:

| Component | Example reference | Relationship |
|---|---|---|
| Complete humanoid | Master product identity | Parent product |
| Actuator assembly | ACT-001 | Component or assembly |
| Motor | MTR-028 | Constituent component |
| Battery system | BAT-001 | Subsystem |
| Camera | CAM-004 | Component |
| Sensor | SNS-012 | Component |
| Controller | CTL-001 | Subsystem or component |
| Frame | FRM-001 | Structural assembly |

These are example reference labels based on the identifier. They must be mapped to the actual product records and must not be mistaken for independently verified manufacturer part numbers.

## 5.1 One master identity, multiple component identities

A manufacturer can establish a hierarchy such as:

```text
MASTER PRODUCT IDENTITY
|
+-- ROBOT IDENTITY
|   |
|   +-- MODEL AX1
|   |
|   +-- SERIAL 000001
|   |
|   +-- BOM 001
|
+-- COMPONENT IDENTITIES
    |
    +-- ACTUATOR 001
    |   |
    |   +-- MOTOR 028
    |   +-- REDUCER
    |   +-- ENCODER
    |   +-- MECHANICAL INTERFACE
    |
    +-- BATTERY 001
    |   |
    |   +-- BATTERY MODULES
    |   +-- BATTERY CELLS
    |   +-- BMS
    |
    +-- CAMERA 004
    |
    +-- SENSOR 012
    |
    +-- CONTROLLER 001
    |
    +-- FRAME 001
```

The master identity connects the complete product.

The component identities provide the more detailed product and physical-unit information.

The relationship allows the manufacturer to retrieve an individual component without losing its context within the complete robot.

## 5.2 Component identity versus component quantity

A reference such as `mtr028` should be interpreted according to the PITN mapping assigned to that field.

If it represents a component reference, it points to the applicable motor record.

If the intended meaning is a quantity of 28 motors, that quantity should be explicitly defined as a quantity field in the associated record.

The identifier alone should not be used to assume that a reference suffix always represents a quantity.

For example:

```text
Motor category: Motor
Motor reference: MTR-028
Quantity: Manufacturer BOM value
```

This avoids confusing a motor's identity with the number of motors installed in a robot.

The same distinction applies to `cam004`, `sns012`, `act001`, and the other component references.

---

# 6. TECHNICAL SPECIFICATIONS — `ts175cm`, `wt075kg`, `dof040`

The identifier contains three encoded technical values.

| Segment | Encoded value | Meaning |
|---|---:|---|
| `ts175cm` | 175 cm | Height |
| `wt075kg` | 75 kg | Weight |
| `dof040` | 40 | Degrees of freedom |

These values provide compact technical references.

The associated technical record should identify:

- What product or configuration the measurement describes.
- The measurement unit.
- The source of the value.
- The applicable model and revision.
- Whether the value is manufacturer-declared, measured, or estimated.
- The date of the measurement or declaration.

For example:

```text
Technical Record
|
+-- Product: AX1
+-- Height: 175 cm
+-- Weight: 75 kg
+-- Degrees of Freedom: 40
+-- Source: Manufacturer-provided
+-- Applicable Revision: Manufacturer-defined
+-- Verification: Evidence-dependent
```

The values should not automatically be interpreted as actuator specifications.

They may describe the overall humanoid robot or a particular product configuration.

The identifier carries encoded values, but the supporting technical record establishes their meaning and evidence.

---

# 7. COUNTRY AND FACILITY — `usfac001`

The identifier connects a country association and facility reference.

## 7.1 Country — `us`

The country reference can connect to:

- Manufacturing country.
- Manufacturer location.
- Assembly location.
- Product origin declaration.
- Applicable regional supply information.

These are not necessarily the same thing.

For example, a company headquartered in one country may manufacture a component in another country and assemble the final robot elsewhere.

The record should distinguish:

```text
Manufacturer Headquarters
Manufacturing Country
Component Origin
Final Assembly Country
Distribution Location
```

The presence of `us` alone does not establish country of origin.

The manufacturer's authoritative origin information must be separately recorded.

## 7.2 Facility — `fac001`

The facility reference can connect to a detailed manufacturing facility record.

Potential information:

- Facility identity.
- Facility name.
- Facility address.
- Facility function.
- Manufacturing operations.
- Applicable production lines.
- Quality systems.
- Production batches.
- Inspection records.
- Facility-specific documentation.

This permits a product identity to connect to its actual manufacturing and assembly history.

---

# 8. QUALITY AND COMPLIANCE — `qc001`, `ce001`, `emc001`

These references connect the product to quality and compliance-related information.

## 8.1 Quality control — `qc001`

The quality-control record can contain:

- Inspection reference.
- Inspection date.
- Inspection location.
- Product or component revision.
- Inspection procedure.
- Test parameters.
- Results.
- Acceptance status.
- Inspector or responsible organization.
- Supporting documentation.
- Corrective action references.

A quality-control reference is useful because a product's quality information can be associated with the exact product, revision, batch, or serialized physical unit to which it applies.

## 8.2 CE-related documentation — `ce001`

This reference can connect to applicable CE-related documentation.

Potential records include:

- Manufacturer declaration.
- Applicable conformity documentation.
- Product identification.
- Applicable legislation.
- Applicable standards.
- Supporting test reports.
- Issuing or responsible organization.
- Document revision.
- Validity or status information.

The presence of `ce001` does not establish that the product is CE compliant.

It identifies a related documentation reference.

## 8.3 EMC-related documentation — `emc001`

This reference can connect to electromagnetic compatibility documentation.

Potential records include:

- EMC test reports.
- Applicable test standards.
- Test laboratory.
- Test date.
- Product configuration.
- Hardware revision.
- Test result.
- Supporting technical documentation.

The reference does not independently establish that EMC testing has been completed or passed.

The actual evidence must be retrieved from the linked record.

---

# 9. WARRANTY, SERVICE, AND FIRMWARE

## 9.1 Warranty — `war001`

The warranty record can connect the product to:

- Warranty provider.
- Warranty start date.
- Warranty duration.
- Warranty terms.
- Applicable product model.
- Applicable serial number.
- Coverage conditions.
- Exclusions.
- Warranty claims.
- Repair or replacement events.

When a product changes ownership, warranty information can remain connected to the product identity, subject to the actual warranty terms and authorized transfer rules.

## 9.2 Service — `srv001`

The service reference connects the product to its service and maintenance history.

Potential records:

- Service provider.
- Service date.
- Service location.
- Service event.
- Fault description.
- Diagnostic result.
- Parts replaced.
- Repairs performed.
- Technician or organization.
- Supporting documents.
- Return-to-service status.

This becomes particularly important for humanoid robots because components may be repaired or replaced many times during the product's operating life.

## 9.3 Firmware — `fw001`

The firmware reference connects the product to its applicable firmware record.

Potential information:

- Firmware name.
- Firmware version.
- Release date.
- Applicable hardware revision.
- Release notes.
- Cryptographic checksum.
- Digital signature reference.
- Update history.
- Compatibility information.
- Rollback information.
- Update authorization.

A firmware update should not silently overwrite the previous version.

The historical version and update event should remain associated with the product's identity.

---

# 10. PROVENANCE, REGISTRY, AND VERSION — `prov001`, `reg001`, `v001`

## 10.1 Provenance — `prov001`

Provenance connects the product to its origin and documented history.

It can include:

- Manufacturer.
- Component manufacturer.
- Supplier.
- Manufacturing facility.
- Manufacturing date.
- Production batch.
- Material origin, where documented.
- Assembly facility.
- Distribution events.
- Ownership events.
- Inspection records.
- Supporting declarations.

For a humanoid robot, provenance can extend down to constituent components.

A manufacturer can therefore identify not only who assembled the robot but also which suppliers manufactured the components installed in it.

## 10.2 Registry — `reg001`

The registry reference connects the identity to the applicable registration record.

The registration record can identify:

- Registered identity.
- Namespace.
- Registration system.
- Registration status.
- Registration date.
- Registry reference.
- Applicable identifier version.
- Associated integrity evidence.

The registry reference is distinct from the registration event itself.

## 10.3 Identifier version — `v001`

This identifies the version of the PITN identity-format convention.

Versioning is important because a product identity format must remain interpretable as the architecture evolves.

The identifier version should be distinguishable from:

- Manufacturer product revision.
- Component revision.
- Firmware version.
- BOM revision.
- Document revision.
- Blockchain transaction or registration version.

These are separate versioning concepts.

---

# 11. HOW THE BLOCKCHAIN REGISTRATION WORKS

The blockchain layer establishes a registration reference for the digital identity.

The registration process can be understood as follows.

### Step 1 — Establish the product identity

The manufacturer or authorized registering party identifies the product and determines the applicable identity information.

The identity is assembled using the PITN-defined structure.

### Step 2 — Associate the namespace

The identity is associated with the `.actuator` namespace.

The namespace establishes the identity classification and resolution context.

### Step 3 — Prepare the registration record

The identity and its registration information are prepared for the applicable registration mechanism.

The registration record can associate the digital identity with the relevant product references.

### Step 4 — Register the identity

The registration mechanism records the identity registration through the blockchain-based process used by PITN.

PITN's documented `.actuator` example demonstrates an actual registration event.

### Step 5 — Preserve registration evidence

The registration evidence can include:

- Registered identity.
- Registration method.
- Network reference.
- Registration status.
- Registration timestamp.
- Relevant record references.
- Integrity evidence.

Public disclosure of wallet-associated details is not necessary for a manufacturer-facing explanation of the identity architecture.

### Step 6 — Connect product information

The master identity is associated with its manufacturer, model, serial, BOM, component, supplier, technical, and lifecycle records.

The blockchain registration does not require every datasheet, image, drawing, or service report to be stored directly on-chain.

### Step 7 — Retrieve and verify

An authorized participant can resolve the identity and retrieve the information permitted by the applicable access rules.

Where an integrity hash or digital signature is used, the verifier can compare the retrieved record or document against the recorded evidence.

This is how the identity can serve as a persistent reference while detailed information remains in appropriate storage systems.

---

# 12. ON-CHAIN AND OFF-CHAIN INFORMATION

The architecture separates the identity and registration layer from the detailed product information layer.

This is important for scalability, privacy, document management, and manufacturer system integration.

## 12.1 Blockchain-associated information

Depending on the registration implementation, the blockchain layer can provide evidence such as:

- Identity registration.
- Namespace association.
- Registration event.
- Timestamp.
- Publicly verifiable registration reference.
- Digital ownership or control reference, where applicable.
- Record or document hashes, where implemented.
- Version or update references, where implemented.

Not every listed item is automatically included in every registration. The applicable registration implementation determines which evidence is actually recorded.

## 12.2 Off-chain product information

The detailed product information can remain in:

- Manufacturer databases.
- ERP systems.
- PLM systems.
- MES systems.
- QMS systems.
- Supplier databases.
- Secure document repositories.
- Technical documentation platforms.
- Service and maintenance systems.
- Authorized application databases.

This allows large and frequently changing records to remain in the systems designed to manage them.

## 12.3 How integrity verification works

A record or document can be associated with a cryptographic hash.

For example:

```text
Manufacturer Datasheet
        |
        v
Document File
        |
        v
Cryptographic Hash
        |
        v
Identity Record Association
        |
        v
Authorized Retrieval
        |
        v
Recalculate Document Hash
        |
        v
Compare With Recorded Hash
```

If the calculated hash matches the recorded hash, that supports the conclusion that the retrieved file matches the file represented by the recorded hash.

It does not, by itself, prove that the document's contents are truthful, that the issuing party is authentic, or that the product complies with a regulation.

Those require separate evidence and verification.

---

# 13. HOW A MANUFACTURER USES THE SYSTEM

The practical manufacturer workflow can be organized into the following stages.

## Stage 1 — Manufacturer registration

The manufacturer establishes or references its manufacturer identity.

Example:

```text
Manufacturer ID: MFG-10001
Legal Name: Manufacturer-provided
Country: Manufacturer-provided
Facilities: Linked records
Products: Linked records
```

The same manufacturer identity can be reused across its products.

## Stage 2 — Product model registration

The manufacturer associates a product model with its manufacturer identity.

Example:

```text
Manufacturer: MFG-10001
Product Family: HRX1
Model: AX1
Product Revision: Manufacturer-defined
```

## Stage 3 — Physical unit identification

The manufacturer associates the actual serialized unit.

Example:

```text
Model: AX1
Serial Number: 000001
Manufacturing Lot: Manufacturer-provided
Facility: FAC-001
Production Date: Manufacturer-provided
```

This separates the product model from the physical product.

## Stage 4 — BOM association

The manufacturer associates the applicable BOM.

Example:

```text
Robot: AX1 / Serial 000001
BOM Reference: BOM-001
BOM Revision: Manufacturer-defined
Approval Status: Manufacturer-defined
Effective Date: Manufacturer-defined
```

The BOM can contain the complete assembly hierarchy.

## Stage 5 — Component association

Each independently identified component is associated with the applicable parent assembly and BOM position.

Example:

```text
Robot AX1
|
+-- Joint Assembly
    |
    +-- Actuator
        |
        +-- Motor
        +-- Reducer
        +-- Encoder
```

The manufacturer part number, supplier, product revision, and physical serial number are retained where available.

## Stage 6 — Supplier association

Each component can be associated with its supplier and original manufacturer.

Example:

```text
Component: Motor
Manufacturer: Motor manufacturer
MPN: Manufacturer-provided
Supplier: Supplier record
Supplier SKU: Supplier-provided
Manufacturing Location: Supplier-provided
```

This allows one component product to be associated with multiple authorized supply sources without confusing the supplier's SKU with the manufacturer's part number.

## Stage 7 — Technical record association

The manufacturer associates relevant technical information.

Examples:

- Datasheets.
- Engineering drawings.
- Dimensions.
- Electrical ratings.
- Torque and speed characteristics.
- Materials.
- Operating temperature.
- Interfaces.
- Firmware.
- Calibration records.
- Test results.

## Stage 8 — Quality and compliance record association

Quality and compliance-related documents are connected to the appropriate product, revision, batch, or physical unit.

## Stage 9 — Lifecycle record association

Manufacturing, shipment, installation, maintenance, firmware, warranty, repair, and replacement events are associated with the identity.

## Stage 10 — Authorized information retrieval

Authorized participants retrieve the records relevant to their role.

For example:

| Participant | Potential information access |
|---|---|
| Manufacturer | Complete product and manufacturing records |
| Component supplier | Its own component and supply records |
| Distributor | Authorized product and commercial information |
| Integrator | Relevant BOM, interface, and compatibility information |
| Service provider | Authorized service and replacement records |
| Owner/operator | Authorized product, warranty, and maintenance information |
| Auditor | Records and evidence within the audit authorization |

The identity remains the common reference. Access to the underlying information depends on permissions and the applicable system configuration.

---

# 14. HOW THE INFORMATION STAYS CONNECTED THROUGH THE LIFECYCLE

A major advantage of persistent product identity is that the identity can remain stable while the information associated with the product changes.

Consider a humanoid robot that undergoes a motor replacement.

### Original configuration

```text
Robot Identity: AX1 / Serial 000001
BOM: BOM-001
Joint: JOINT-001
Actuator: ACT-001
Motor: MTR-028
```

### Service event

The original motor is removed and a replacement motor is installed.

The system records:

```text
Lifecycle Event: Motor Replacement
Robot: AX1 / Serial 000001
Joint: JOINT-001
Actuator: ACT-001

Removed Component:
Original Motor Identity

Replacement Component:
New Motor Identity

Service Record:
SRV-001

Installation Date:
Recorded service date

Technician:
Authorized service record

Evidence:
Applicable service documentation
```

### Result

The robot retains its original master identity.

The historical motor remains associated with its previous installation period.

The replacement motor receives its own identity or component-instance reference.

The current BOM and installation relationship are updated through a new version or event.

The history is retained rather than silently overwriting the previous configuration.

This makes it possible to identify:

- Which motor was originally installed.
- When it was removed.
- Which replacement was installed.
- Which supplier supplied the replacement.
- Which service organization performed the work.
- Which technical and inspection records apply.

The same approach applies to actuators, reducers, batteries, cameras, sensors, controllers, firmware, and other replaceable components.

---

# 15. HOW A PRODUCT IDENTITY SUPPORTS SUPPLY-CHAIN TRACEABILITY

The same identity can connect the product to multiple organizations and supply-chain stages.

Example:

```text
COMPONENT IDENTITY
|
+-- Original Manufacturer
|
+-- Component Product Model
|
+-- Manufacturing Facility
|
+-- Production Batch
|
+-- Quality Record
|
+-- Distributor
|
+-- Supplier
|
+-- Purchase Record
|
+-- Warehouse Location
|
+-- Robot BOM
|
+-- Installation Record
|
+-- Service History
|
+-- Replacement History
```

This provides a structured route from a component identity to its associated supply-chain information.

A manufacturer can identify the original component manufacturer.

A procurement team can identify suppliers offering the component.

A warehouse can associate the product with inventory and location records.

An integrator can connect the component to a robot BOM.

A service organization can retrieve the component's replacement and maintenance information.

The same identity reference can be reused across these stages, subject to the relevant permissions and data relationships.

---

# 16. CONNECTION TO THE PITN 34-NAMESPACE ARCHITECTURE

`.actuator` is one part of the broader PITN namespace architecture.

The 34 namespaces classify different robotics products, assemblies, and components.

For example:

| Namespace | Identity category |
|---|---|
| `.robotsystem` | Complete robot systems |
| `.roboticarm` | Robotic arm assemblies |
| `.roboticleg` | Robotic leg assemblies |
| `.robotichand` | Robotic hand assemblies |
| `.roboticwrist` | Robotic wrist assemblies |
| `.roboticjoint` | Robotic joint assemblies |
| `.kinematiclink` | Kinematic links |
| `.actuator` | Actuators |
| `.reducer` | Reducers |
| `.mechanicalinterface` | Mechanical interfaces |
| `.encoder` | Encoders |
| `.fastener` | Fasteners |
| `.rollingbearing` | Rolling-element bearings |
| `.robotsensor` | Robotic sensors |
| `.sensingmodule` | Integrated sensing modules |
| `.torquesensor` | Torque sensors |
| `.forcesensor` | Force sensors |
| `.forcetorque` | Force/torque sensors |
| `.safetysensor` | Safety-related sensors |
| `.controlsystem` | Control systems |
| `.robotcontroller` | Robot controllers |
| `.safetycontroller` | Safety controllers |
| `.batterymodule` | Battery modules |
| `.batterycell` | Battery cells |
| `.powerconverter` | Power converters |
| `.powerdistribution` | Power distribution |
| `.circuitboard` | Circuit boards |
| `.electricalconnector` | Electrical connectors |
| `.cableharness` | Cable harnesses |
| `.visionmodule` | Vision modules |
| `.visionsensor` | Vision sensors |
| `.cameramodule` | Camera modules |
| `.endeffector` | End effectors |
| `.toolchanger` | Tool changers |

The 34 namespaces provide classification categories for the physical component ecosystem.

The `.actuator` example demonstrates how a namespace can be used within the PITN identity architecture.

The manufacturer can associate the identities of different components with the complete robot identity and its BOM.

This allows the framework to extend beyond actuators to the broader physical architecture of humanoid robots and other manufactured products.

---

# 17. HOW EXISTING MANUFACTURER SYSTEMS CONNECT

The PITN architecture is intended to complement existing manufacturer systems.

It does not require a manufacturer to discard its existing databases or replace its ERP, PLM, MES, CAD, PDM, QMS, WMS, or CMMS environment.

The common identity reference connects information maintained by those systems.

| Existing system | Information connected to the identity |
|---|---|
| ERP | Manufacturer, supplier, procurement, purchase orders, and commercial records |
| PLM | Product models, engineering revisions, and product structures |
| MES | Manufacturing execution, production batches, and assembly records |
| CAD | Component geometry and assembly references |
| PDM | Engineering files and document revisions |
| QMS | Quality inspections, nonconformances, and quality evidence |
| WMS | Warehouse inventory, storage, and location records |
| CMMS | Maintenance, service, and equipment records |
| Supplier systems | Supplier products, specifications, and commercial offers |

The manufacturer's own system remains the authoritative source for its records.

The PITN identity provides the shared reference that allows the relevant records to be connected.

A manufacturer-specific integration maps the identity and its relationships to the manufacturer's actual data fields, APIs, databases, permissions, and workflows.

PITN's `.actuator` framework is an existing identity implementation example used within PITN. The manufacturer's adoption involves mapping its own records and interfaces to that framework.

The distinction is between the functioning PITN identity framework and the configuration of each adopting manufacturer's environment.

---

# 18. WHAT REGISTER ONCE, LINK EVERYTHING, VERIFY EVERYWHERE MEANS

The phrase describes three different operations.

## REGISTER ONCE

Establish the persistent product identity and its namespace association.

The identity becomes the common reference for the product.

It does not mean every future product event is recorded in one transaction or that all product information is permanently frozen at initial registration.

## LINK EVERYTHING

Associate the identity with the relevant product and component records.

These can include:

- Manufacturer.
- Model.
- Serial number.
- BOM.
- Component identities.
- Suppliers.
- Technical specifications.
- Quality records.
- Compliance documentation.
- Provenance.
- Warranty.
- Service.
- Firmware.
- Ownership and distribution.
- Lifecycle events.

Existing records can be referenced rather than repeatedly recreated.

## VERIFY EVERYWHERE

Allow authorized participants to resolve the identity and check the relevant records and evidence.

Depending on the implementation, verification can include:

- Identity and namespace resolution.
- Registration evidence.
- Digital signatures.
- Document integrity checks.
- Record version checks.
- Source attribution.
- Manufacturer identity checks.
- Component relationship checks.
- Access authorization.

Verification is not a single universal claim that every field is accurate or every product is compliant.

Each verification result must identify what was checked, what evidence was used, and what the result establishes.

---

# 19. THE COMMERCIAL APPLICATION — HUMANOIDPARTS.AI

Once a component has a persistent identity and its technical information is connected, the same identity can serve as a reference for commercial supply-chain information.

The commercial information sequence becomes:

**Supplier → Part → Specification → Price → MOQ → Lead Time → Location → Certification → Alternatives → Compatibility → Availability**

For example, a registered actuator component can connect to:

```text
ACTUATOR IDENTITY
|
+-- Original Manufacturer
|
+-- Manufacturer Part Number
|
+-- Product Revision
|
+-- Technical Datasheet
|
+-- Supplier A
|   +-- Supplier SKU
|   +-- Price
|   +-- MOQ
|   +-- Lead Time
|   +-- Inventory
|
+-- Supplier B
|   +-- Supplier SKU
|   +-- Price
|   +-- MOQ
|   +-- Lead Time
|   +-- Inventory
|
+-- Alternative Products
|
+-- Compatibility Records
|
+-- Quality and Certification Evidence
```

The same product identity can be associated with multiple commercial offers.

A supplier's SKU remains the supplier's identifier.

The manufacturer's original part number remains preserved.

An alternative product is not automatically interchangeable. Engineering review or testing may be required.

Commercial information should include its source and last verification date.

This creates the foundation for HumanoidParts.ai to connect component identification with product discovery, supplier information, and sourcing.

---

# 20. UNIVERSAL PRODUCT APPLICATION

Although the PITN `.actuator` example is robotics-focused, the underlying identity principle can apply to other manufactured products.

The same general architecture can organize:

- Humanoid robots.
- Industrial robots.
- Collaborative robots.
- Automotive products.
- Aircraft components.
- Electronics.
- Batteries.
- Industrial machinery.
- Medical equipment.
- Mechanical assemblies.
- Replacement parts.
- Manufactured subcomponents.

The namespace and product classification must match the product category.

A product identity can then connect the relevant manufacturer, component, specification, supplier, quality, provenance, and lifecycle information.

The information model is extensible because the product identity is separate from the detailed records associated with it.

A manufacturer can add new information relationships without changing the underlying physical product identity every time a service record, document, supplier offer, or maintenance event is added.

---

# 21. THE PRACTICAL RESULT

The `.actuator` framework changes the way product information can be organized.

Without a common identity reference, a participant may need to reconcile multiple identifiers:

```text
Manufacturer Model
Manufacturer Serial
Manufacturer Part Number
Supplier SKU
BOM Number
Component Number
Warehouse Number
Service Reference
Warranty Reference
Document Reference
```

With the PITN identity architecture, those records can be associated with one persistent product or component identity.

The identity does not eliminate the original identifiers.

It connects them.

The manufacturer continues using its own systems.

The supplier continues using its own product and commercial records.

The distributor continues using its own SKU and sales records.

The service provider continues maintaining its own service records.

The common identity provides a way to connect those records to the same physical product or component.

This is the central purpose of the architecture.

---

# 22. FINAL TECHNICAL POSITION

The PITN `.actuator` identity example demonstrates a structured digital identity reference for a robotics-related product.

Its 27 encoded segments identify product, manufacturer, model, serial, BOM, component, supplier, technical, facility, quality, compliance-related, warranty, service, firmware, provenance, registry, and identifier-version references.

The `.actuator` namespace provides the identity classification context.

The blockchain registration establishes a registration reference for the digital identity.

The associated information model connects the identity to detailed product and component records.

The manufacturer can use the same identity reference to organize its product structure, BOM, supplier information, technical documentation, quality records, and lifecycle history.

Authorized participants can retrieve and verify the information available to them according to the applicable access and evidence rules.

The framework is designed to complement existing manufacturer systems rather than replace them.

**One identity can connect the manufacturer, product, physical unit, BOM, components, suppliers, technical information, supporting evidence, and lifecycle records.**

**PITN establishes the shared identity foundation. ROBOPARTS.ai applies it to robotics component identity and BOM information. HumanoidParts.ai extends it into the commercial parts economy.**

**REGISTER ONCE. LINK EVERYTHING. REDUCE DUPLICATION. VERIFY EVERYWHERE.**

---

## AUTHORSHIP AND INTELLECTUAL PROPERTY

**Author:** Aaron Bailot  
**Founder and Sole Owner:** POWER IN THE NUMBERS, LLC  
**Architecture:** POWER IN THE NUMBERS (PITN)  
**ORCID:** 0009-0006-2810-6829

All Rights Reserved — Aaron Bailot / POWER IN THE NUMBERS (PITN).

PITN retains ownership of its original intellectual property, subject to separately identified third-party rights and applicable licenses.

Publication and technical evaluation do not transfer ownership or grant commercial implementation rights.

Commercial implementation, licensing, integration, redistribution, or derivative commercial use requires a separate written agreement with the applicable rights holder.
