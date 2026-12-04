---
title: "Framework for Energy Efficiency Management"
abbrev: "GREEN-Framework"
docname: draft-ietf-green-framework-latest
category: info
stand_alone: yes

ipr: trust200902
area: OPS
wg: GREEN
kw:
  - framework
  - energy
  - efficiency
  - savings
  - management
submissiontype: IETF
consensus: true

coding: utf-8
pi: [toc, sortrefs, symrefs]

venue:
  group: "Getting Ready for Energy-Efficient Networking"
  type: ""
  mail: "green@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/green/"
  github: "ietf-wg-green/draft-ietf-green-framework"
  latest: "https://ietf-wg-green.github.io/draft-ietf-green-framework/draft-ietf-green-framework.html"


author:

 - ins: B. Claise
   fullname: Benoit Claise
   organization: Everything OPS & Arrcus
   email: benoit@everything-ops.net
 - ins: L. Contreras
   fullname: Luis M. Contreras
   organization: Telefonica
   email: luismiguel.contrerasmurillo@telefonica.com
 - ins: J. Lindblad
   fullname: Jan Lindblad
   organization: All For Eco
   email: jan.lindblad+ietf@for.eco
 - ins: M. Palmero
   fullname: Marisol Palmero
   organization: Independent
   email: marisol.ietf@gmail.com
 - ins: E. Stephan
   fullname: Emile Stephan
   organization: Orange
   email: emile.stephan@orange.com
 - ins: Q. Wu
   fullname: Qin Wu
   organization: Huawei
   email: bill.wu@huawei.com

normative:
  RFC8348:

informative:

   RFC9562:

   GreenTerminology: I-D.ietf-green-terminology

   GreenUseCases: I-D.ietf-green-use-cases

   PowerAndEnergy: I-D.ietf-green-power-and-energy-yang

   CapabilityDiscovery: I-D.claise-green-capability-discovery

   PetraApi:
     title: "Path Energy Traffic Ratio API (PETRA)"
     author:
       - ins: A. Rodriguez-Natal
         name: Alberto Rodriguez-Natal
       - ins: L.M. Contreras
         name: Luis M. Contreras
       - ins: M. Palmero
         name: Marisol Palmero
       - ins: J. Lindblad
         name: Jan Lindblad
       - ins: A. Gallego Sanchez
         name: Adrian Gallego Sanchez
     seriesinfo:
       Internet-Draft: draft-petra-green-api-05
     date: 2026-10-31

--- abstract

Recognizing the urgent need for energy efficiency, this document specifies a management framework focused on networks, devices and device components within, or connected to, interconnected systems. The framework aims to enable energy usage optimization, based on the network condition while achieving the network's functional and performance requirements (e.g., improving overall network utilization) and also ensure interoperability across diverse systems. Leveraging data from existing use cases, it delivers actionable metrics to support effective energy management and informed decision-making. Furthermore, the framework defines mechanisms for representing and organizing timestamped telemetry data using YANG data models and metadata, enabling transparent and reliable monitoring. This structured approach facilitates improved energy efficiency through consistent energy management practices.

--- middle

# Introduction

{{GreenUseCases}} analyzes use cases such as "Incremental Application of the GREEN Framework" and "Consideration of other domains for end-to-end metrics"; these cases demonstrate the need for structured network device management that supports energy-efficient operations. The framework establishes foundational components for:

* Standardization: Ensuring consistent practices across devices and network segments to facilitate interoperability.
* Energy efficiency management: Providing guidelines to identify inefficiencies, balance energy usage with network/resource/component utilization, and implement improvements.
* Scalability: Approaches that handle increasing network size and complexity.
* Cost reduction: Optimizing energy usage to lower operational costs and extend equipment lifecycles.
* Competitiveness: Enabling organizations to maintain competitive infrastructure through enhanced sustainability
* Environmental impact: Supporting broader energy optimization practices and sustainability initiatives by reducing carbon footprints.
* Simplified implementation: Streamlining deployment of energy-efficient measures to minimize service disruptions.
* Security: Protection of power state and consumption data.

This document specifies an Energy Efficiency Management framework for devices within, or connected to, communication networks, addressing the use cases in {{GreenUseCases}}.

The framework covers devices and components that can be monitored and controlled for energy management purposes:

- Power consumers: Routers, switches, servers, storage systems, and their components (line cards, fans, disks, processors, GPUs)
- Power sources: Uninterruptible power supplies (UPS), Power Distribution Units (PDUs), Power over Ethernet (PoE) switches, renewable energy systems, and their components (battery cells, inverters, photovoltaic panels)
- Monitored entities: Any network-attached device or component with a Universally Unique Identifier (UUID) {{?RFC9562}} that influences power or energy consumption

This framework defines conceptual requirements and architectural patterns for energy efficiency management. The companion YANG data model {{PowerAndEnergy}} provides the implementable specification, including:

- Power and energy metric definitions and units
- Measurement accuracy representation
- Hierarchical default value inheritance
- {{RFC8348}} hardware data model link with energy attributes

Implementers are expected to refer to both documents: this framework for understanding requirements and use cases, the YANG data model for implementation details and data structures.

## Terminology

The following terms are defined in {{GreenTerminology}}: Energy, Power, Energy Object, Energy Management, Energy Monitoring, Energy Control, Energy Management System (EnMS), Device, Component, Meter (Energy Meter), Power Inlet, Power Outlet, Power Interface, Power Source, Power Factor, Power State, Power State Set, Nameplate Power, Energy Efficiency, Energy Efficiency Management, Energy Saving, Energy-Aware Intent. The term Power Cap is defined in {{PowerAndEnergy}}.



This document uses the terms Power and Energy as further elaborated in {{GreenTerminology}}:

- Power refers to the instantaneous rate at which a device consumes or produces electrical energy (typically expressed in watts).
- Energy, by contrast, represents the cumulative amount of work performed over time (typically expressed in joules or watt-hours).

Both concepts are required within the YANG modules: Power enables real-time monitoring, control, and optimization of device operation, while Energy provides a time-integrated view necessary for accounting and reporting. For completeness and alignment with existing operational models and use cases, this specification includes both Power and Energy attributes.

## EMAN Data Model Compatibility {#eman-compat}

The GREEN framework builds upon the conceptual foundations of the Energy MANagement (EMAN) framework {{?RFC7326}} and its associated SNMP-based data models {{?RFC7460}} {{?RFC7461}}.  {{eman-mapping-table}} shows the correspondence between the EMAN MIB objects and the GREEN YANG data model {{PowerAndEnergy}}; it is a migration aid, not a one-to-one mapping (see the "Relationship to the EMAN Work" section of {{PowerAndEnergy}}).  Energy collection scheduling objects from {{?RFC7460}} (e.g., `eoEnergyCollectionStartTime`) are not carried forward, as collection timing is managed through YANG-Push subscriptions {{?RFC8641}}. Implementations currently supporting the EMAN MIBs can use this correspondence as a migration path toward YANG/NETCONF/RESTCONF-based energy management.


| EMAN MIB Object | GREEN YANG Data Model |
|-|:-|
| `eoPowerTable` / `eoEnergyTable` | `energy-objects` container |
| `eoPowerEntry` | `energy-object` list |
| `eoPower` | `instantaneous-power-received` minus `instantaneous-power-provided` |
| `eoEnergyConsumed` | `total-energy-received` |
| `eoEnergyProvided` | `total-energy-provided` |
| `eoPowerAdminState` | `admin` identityref (energy-control tree) |
| `eoPowerOperState` | `oper` identityref (energy-objects tree) |
| `eoPowerStateEnterReason` | no equivalent (not carried forward) |
| `PowerStateSet` | identities derived from `power-state`: `power-state-on`, `power-state-off`, `power-state-sleep` |
| `eoRelationTable` | `relationship` list |
{: #eman-mapping-table title="EMAN MIB to GREEN YANG Mapping"}

# Motivation

## Impact on Energy Metrics

The framework aims to enhance the creation of energy metrics with actionable insights by:

* Standardizing metrics: Establishing consistent measurement protocols for energy consumption and efficiency.
* Enhancing data collection: Facilitating comprehensive monitoring and data aggregation across devices.
* Supporting real-time monitoring: Enabling dynamic tracking and immediate optimization of energy usage.
* Integration across devices: Ensuring interoperability for network-wide data analysis.
* Providing actionable insights: Translating raw data into meaningful information for decision-making.
* East-west traffic impact: Addressing the increasing energy footprint of east-west traffic in data centers and distributed systems by providing a framework for measuring and optimizing energy consumption in these environments.

## Device Readiness

While many modern networking devices have basic energy monitoring capabilities, these are often proprietary. The framework defines requirements to enhance these capabilities, enabling standardized metric production and meaningful data contributions for energy management goals.

# Reference Model

   The framework introduces the concept of a Power Interface.

   A Power Interface is defined as an interconnection among devices where energy can be provided, received, or both. There are some similarities between Power Interfaces and network interfaces. A network interface can be set to different states, such as sending or receiving data on an attached line. Similarly, a Power Interface can be receiving or providing energy.

   The most basic example of Energy Management is a single device reporting information about itself.  In many cases, however, energy is not measured by the device itself but is measured upstream in the power distribution tree.  For example, a Power Distribution Unit (PDU) may measure the energy it supplies to attached devices and report this to an Energy Management System.  Therefore, devices often have relationships to other devices or components in the power network.  An Energy Management System (EnMS) generally requires an understanding of the power topology (who provides power to whom), the metering topology (who meters whom), and the potential aggregation (who aggregates values of others).

   The relationships build on the Power Interface concept. The different relationships among device(s)/component(s), as specified in this document, include power source, Metering, and Aggregation Relationships.

The GREEN Framework Reference Model is represented in {{fig-green-reference-model}}.

~~~
{::include art/green_ascii.txt}
~~~
{: #fig-green-reference-model title="GREEN Framework Reference Model" }

The current GREEN Working Group deliverables primarily focus on the Energy Management Layer while preserving architectural extensibility toward Service Consumption Layer functions.

The GREEN Framework defines a complete conceptual architecture for energy-efficiency management. Not all logical functions are necessarily standardized within the current GREEN Working Group charter.

The current work primarily focuses on energy monitoring, metrics, inventory correlation, and control capabilities supported through YANG-based data models. Service-level applications, reporting functions, sustainability dashboards, lifecycle management integrations, and external API consumption are represented in the framework to provide architectural context and support future extensibility.

The main elements in the framework are as follows:

* (a), (d) Discovery and Inventory

* (b) Expose monitored energy efficiency metrics from the Controller: The Controller exposes aggregated GREEN metrics to the EnMS. Reported data includes power consumption, energy counters, power state, and efficiency indicators, after Controller-level aggregation and normalization. Data is delivered via YANG-Push {{RFC8641}} subscriptions or retrieved via NETCONF/RESTCONF. The Controller's data model can reuse the identities, types, and groupings of the "ietf-power-and-energy-types" YANG module {{PowerAndEnergy}}, so that the values exposed over (b) have the same definitions as those that the devices report over (e).

* (c) Static Reference Data: power and energy reference values obtained from sources external to the managed network, such as manufacturer datasheets, equipment specifications, and energy efficiency certification records. This data is typically retrieved once at onboarding time or when new equipment is introduced, and cached for subsequent use. It does not require an EnMS and may be obtained prior to device deployment.

  Interface (c) is complementary to, but distinct from, interface (d). Interface (d) concerns the discovery of device identity and operational capability through the management plane, information that the device itself reports at runtime. Interface (c) concerns reference data about a device's power characteristics that originates from the manufacturer or an external repository, independently of whether the device is reachable or deployed. A practical example is nameplate power values: these may be loaded into the Controller from a vendor datasheet via (c) before the device is installed, and later correlated with the device identity discovered via (d).

  When the reference data follows a YANG data model, it can be provided as a YANG instance data file {{?RFC9195}}, for example the Nameplate Power and certifications of {{PowerAndEnergy}} published for a given platform. The Controller then uses the same schema for the data obtained before deployment over (c) and for the data the running device reports over (d), and can compare the two. Reference data that follows no YANG data model, such as a datasheet document or a certification registry, is obtained by means outside the scope of this framework.

* (e) Expose monitored power and energy from device: each Energy Object exposes raw operational energy-related telemetry directly to the Controller. Reported data includes instantaneous power, energy counters, power state, data-source accuracy metadata, and energy efficiency certifications, as defined in {{PowerAndEnergy}}. Data is delivered via YANG-Push {{RFC8641}} subscriptions or retrieved via NETCONF/RESTCONF. This interface is the primary source of device-level data that the Controller aggregates and normalizes before reporting it to the EnMS via interface (b). Devices may also provide traffic and utilization metrics over the same management channel; those metrics are outside the scope of this framework.

* (f) Control Energy Saving

* (g) API Service Interface: enables access for service consumption, enabling data retrieval, control, and integration through API, e.g., {{PetraApi}}. The bidirectional arrows represent retrieval (GET) going up and control intents (SET/RPC) going down through the same API interface.

Inventory information, referring to interfaces (a) and (d), may originate from device self-discovery, manufacturer datasheets, asset-management systems, or other authoritative metadata repositories. The controller is responsible for correlating these sources and exposing a consistent inventory view.

The reference model covers every network device and component that has a Universally Unique Identifier (UUID) and can represent or influence power or energy consumption. If the component can be uniquely identified, it can be modeled.

Interface (b) carries the dynamic, aggregated GREEN metrics from the Controller to the EnMS. Interface (c) brings static reference data, such as datasheet and certification values, into the Controller; it does not involve the EnMS.

The monitoring interface (e) monitors more aspects than just power and energy, (for example traffic monitoring) but this is not covered in the framework.

The control interface (f) allows both local management and network-wide management. Network-wide management can be used to fulfill an intent, e.g., turning energy saving capabilities on or off globally based on discovered inventory capabilities.

Note that the GREEN framework specifies logical blocks, however, the Energy Efficiency Management function might be implemented inside the device, based in {{RFC8348}}, in the controller, or a combination of both.

Even if the reference model implicitly assumes a hierarchical network structure, this assumption acknowledges that conventional networks have flatter and anticipate more distributed topologies.

Examples of applications consuming GREEN framework data include carbon-aware workload placement, sustainability reporting, lifecycle management, and energy-aware traffic engineering.

These logical interfaces defined by the GREEN Framework are expected to be realized through YANG-based data models, primarily the GREEN Power and Energy YANG model {{PowerAndEnergy}} together with {{RFC8348}} hardware inventory models and associated telemetry mechanisms.

In scope:

- Devices
- Chassis,
- Line cards, modules, ports
- Power supply units (PSUs), fans, thermal units
- Accelerators, GPUs, NPUs
- Virtualized components where applicable
- Any element providing power, energy


## Data Collection Architecture

### Telemetry Push Pattern

The framework recommends a push-based telemetry model for energy efficiency data collection, where network devices stream power and energy measurements to management systems rather than waiting for poll requests.

For energy monitoring specifically, push-based telemetry offers:

- Temporal accuracy: Energy consumption varies over time; push models capture variations that polling might miss.
- Reduced latency: Anomalies (power spikes, efficiency degradation) are detected immediately.
- Network and data collection efficiency: Eliminates repetitive poll/response cycles.
- Scalability: Controllers can subscribe once rather than poll continuously.

Following the YANG-Push approach, several parameters from EMAN {{?RFC7460}} are not needed in this framework:

- eoEnergyCollectionStartTime: Collection timing is managed by YANG-Push subscriptions.
- eoEnergyMaxConsumed/eoEnergyMaxProduced: Devices do not store energy time series; controllers handle historical data.
- Energy collection parameters table: Replaced by YANG-Push subscription configuration.

Each YANG-Push notification carries the time at which it was generated {{?RFC8639}}. The Energy counters of {{PowerAndEnergy}} are cumulative since their last reset, so the Energy received or provided over an interval is the difference between two counter values, each taken with its notification time. A counter that decreases indicates a reset, for example after a reboot; the Energy for that interval cannot be computed from the counters alone.

### Controller vs. Device Initiated

The framework supports both initiation models:

- Controller-Initiated:
  - Controller subscribes to Energy Objects streaming.
  - Provides centralized control over monitoring scope and frequency
  - Enables dynamic adjustment of monitoring based on operational needs

- Device-Initiated:
  - Devices can autonomously report critical energy events
  - Useful for threshold violations or hardware failures
  - Complements controller-initiated subscriptions

### Energy Object Identification

Every Energy Object (e.g., a device, a chassis, a line card, or a power supply) needs a stable identity, so that energy data, control actions, and inventory records refer to the same physical thing across every system that handles it.

The device is the source of truth for the identity of its own Energy Objects. The device reports an identifier for each Energy Object and, where the Energy Object is a hardware component, a reference to that component in the "ietf-hardware" module {{RFC8348}} {{PowerAndEnergy}}. When the component reports a Universally Unique Identifier (UUID) {{?RFC9562}} through {{RFC8348}}, that UUID is the preferred key for correlation with external inventory, asset-management, and lifecycle tracking systems. The Controller and the EnMS read these identifiers; they do not write them.

The Controller also needs its own identifier for each Energy Object, to which it attaches management configuration, such as an administrative Power State or an energy-saving policy, within its management domain. The Controller assigns this identifier when it first discovers the Energy Object.

The Controller is responsible for maintaining the mapping between its own identifier and the device-reported identifiers, so that an operator who looks up a component in an inventory system can act on it through the Controller.

### Measurement Accuracy and Data Source Classification

Power and energy data reported by network elements differ significantly in origin and reliability. Some values are derived from calibrated sensors, while others are based on manufacturer specifications, historical observations, or analytical models. To ensure meaningful comparison, aggregation, and interpretation, the framework requires all reported energy-related metrics to include an explicit indication of measurement accuracy.

The framework defines a common classification of data accuracy covering unknown, estimated, and directly measured values. Measured data is further differentiated by precision levels. This classification enables consumers of the data to assess reliability, prioritize upgrades, support regulatory compliance, and avoid incorrect aggregation or double counting across measurement domains.

Detailed accuracy categories, and extensibility mechanisms are specified in the GREEN YANG data model {{PowerAndEnergy}}.

### Industry-Standard Certifications

In addition to measurement accuracy, the framework supports the reporting of industry-standard energy efficiency certifications, per Energy Object, when available (for example a PSU). These certifications provide vendor- or laboratory-validated benchmarks that characterize the designed efficiency of equipment and components.

Certification information complements measurement accuracy by providing a stable, device-level reference for procurement, compliance, and lifecycle management, while accuracy indicators describe the reliability of operational measurements. Together, these mechanisms enable informed assessment of both expected and observed energy performance.

The purpose of this framework and YANG module is not to identify all certifications, but to establish a foundation for future extensions. Detailed certification models and encoding rules are defined in the companion GREEN YANG data model.


### Extensibility Through YANG Identities

The accuracy hierarchy uses YANG `identityref` to allow vendor-specific extensions.
Any implementation may derive a new identity from the base `accuracy-measured` identity to record vendor-specific calibration metadata; in this way, interoperability is preserved.
The full identity hierarchy is defined in the "ietf-power-and-energy-types" YANG module of {{PowerAndEnergy}}, from which a vendor-specific identity is derived.

### Hierarchical Data Model and Default Value Inheritance

The framework leverages the hierarchical structure of the "ietf-hardware" YANG module {{RFC8348}} to minimize redundant data reporting and simplify device implementation. The framework refers to these containment relationships as parent-child relationships.

Energy Objects inherit their hierarchical containment relationships from the hardware component tree. For example:

- A chassis (parent) contains line cards (children).
- Each line card (parent) contains ports (children).
- A chassis (parent) contains power supply units (children).

Energy metrics and metadata follow these same hierarchical relationships, enabling:

- Child components inherit measurement accuracy from their parent unless explicitly overridden.
- Reduced reporting overhead: Devices only transmit accuracy metadata for components that differ from their parent.
- Hierarchical validation: Controllers leverage the device containment tree (per {{RFC8348}}) to verify parent measurements by aggregating child values.

The GREEN YANG data model {{PowerAndEnergy}} implements hierarchical defaults for key attributes.

For measurement accuracy, the default behavior is inheritance from the parent object (expressed as `accuracy-like-parent` in {{PowerAndEnergy}}), meaning:

- If a chassis reports accuracy at the gold tier (+/-5%), all child components (line cards, ports, fans) automatically inherit that accuracy tier.
- Only components whose accuracy differs from their parent need to explicitly report a value.

Example:

~~~
Chassis (accuracy: gold +/-5%)
+-- Line Card 1 (inherits: gold +/-5%)  <- No need to report
|-- Line Card 2 (inherits: gold +/-5%)  <- No need to report
|-- PSU 1 (explicit: silver +/-10%)     <- Must report (differs)
~~~

This reduces YANG-Push telemetry volume while maintaining accuracy transparency.

### Fixed Units for Power and Energy Values

The GREEN YANG data model {{PowerAndEnergy}} uses fixed units for all Power and Energy leaves, rather than a variable-scale approach.
Power and Energy are reported per direction, received and provided, as unsigned values.
Instantaneous Power received and provided, and the Power Cap, are expressed in milliwatts (mW), Nameplate Power in watts (W), and Energy received and provided in milliwatt-hours (mWh).
This design eliminates a class of interoperability errors that would arise if different implementations applied different unit multipliers to the same value, and simplifies YANG-Push consumers since no per-instance unit resolution is required before values can be compared or aggregated.
The integer types used (uint64 for Power and Energy) provide sufficient range to represent the Power of any foreseeable network device or aggregate without overflow.

### Power Factor

The YANG data model {{PowerAndEnergy}} introduces a power-factor leaf to capture Power Factor (PF), enabling controller engines to accurately compute real power. PF is essential for accurately estimating real power consumption in AC-powered components, especially Power Supply Units (PSUs).

The `power-factor` leaf defaults to 100 (unity power factor), meaning:
- Devices with typical resistive loads don't need to report power factor
- Only devices with significant reactive power (motors, large PSUs) need explicit values
- Simplifies data for most networking equipment



## Typical Power Topologies

   The following reference model describes physical power topologies that exist in parallel with a communication topology. While many more topologies can be created with a combination of devices, the following are some basic ones that show how Energy Management topologies differ from Network Management topologies. Only the controller, devices and components, are depicted here, as the Network Domain Level remains identical.

 NOTE:

* "###" is used to denote a transfer of energy using Power Interface.

* "- >" is used to denote a transfer of information using Network Interface.

### Basic Power Supply

This covers the basic example of router connected to Power Outlet in the wall.

~~~
{::include art/basic_power_ascii.txt}
~~~
{: #fig-basic_power title="Reference Model Example: Basic Power Supply" }

### Meter with Legacy Device

This covers the basic example of a device connected to a wall Power Outlet, with a Meter placed in the wall Power Outlet, because the device cannot monitor its power, energy, or demand.

~~~
{::include art/physical_meter_ascii.txt}
~~~
{: #fig-physical_meter title="Reference Model Example: Meter with Legacy Device" }

When the EnMS discovers the Meter, it must know for which Energy Object(s) it measures power or energy. This is the Metering Relationship ({{relationships}}).

### Meter with New Device

This covers the example of device connected to wall Power Outlet, with a Meter placed in the wall Power Outlet, because the previous device was not able to monitor its power, energy, demand.

~~~
{::include art/physical_meter_new_device_ascii.txt}
~~~
{: #fig-new_device title="Reference Model Example: Meter with New Device" }


The most important issue in such a topology is to avoid the double counting in the Energy Management System (EnMS). The Meter reports the Energy transmitted, while the connected Device/Component might also report its consumed Energy. Those two values are identical. Without the knowledge of this specific topology, that is the Metering Relationship between the two Energy Objects, the EnMS will double count the Energy consumed in the network.


### Power over Ethernet

This covers the example of a switch port (Power Outlet) that provides energy with Power over Ethernet (PoE) to PoE end points (camera, access port, etc.).

~~~
{::include art/power_over_ethernet_ascii.txt}
~~~
{: #fig-power_ethernet title="Reference Model Example: Power over Ethernet" }

Double counting is also an issue in such an example. The switch port, via its Power Outlet, reports the Energy transmitted, while the PoE End Point, via its Power Inlet, reports its Energy consumed.

A second issue in such an example is the control topology. The controller must have the knowledge that, if it shuts down the switch port, it will also switch off the connected PoE End Point, as a consequence. This is the Power Source Relationship ({{relationships}}).

On top of that, there might be two control points for the PoE End Point. First the connected switch port but also the controller direct connection to the PoE End Point (f). Via this interface, the controller might for example put the PoE End Point to a lower Power State.



### Single Power Supply with Multiple Devices

This covers the example of a smart PDU that provides energy to a series of routers in a rack.

~~~
{::include art/multiple_devices_ascii.txt}
~~~
{: #fig-multiple_devices title="Reference Model Example: Single Power Supply with Multiple Devices" }

### Multiple Power Supplies with Single Device

This covers the example of a device, such as a router with redundant power supplies, that receives energy from two or more Power Supplies through separate Power Inlets.

The Energy received by the device is the sum over all its Power Inlets {{PowerAndEnergy}}, while each Power Supply reports the Energy it provides. The Power Source Relationships between the device and each Power Supply tell the EnMS that these values describe the same Energy, so that it is counted once.

The control topology differs from the single-supply case: switching off one Power Supply does not switch off the device. Before acting on a Power Supply, for example for maintenance, the Controller needs all the Power Source Relationships of the device, to verify that the remaining Power Supplies can carry its load.

~~~
{::include art/multiple_power_ascii.txt}
~~~
{: #fig-multiple_power title="Reference Model Example: Multiple Power Supplies with Single Device" }


## Relationships {#relationships}

The framework for Energy Management needs to describe a means to monitor and control devices and components, and it needs to describe the relationships among, and connections between, devices and components.

Two Energy Objects can establish an Energy Object Relationship to model the deployment topology with respect to Energy Management.

Relationships are modeled with a Relationship that contains the identifier of the other participant, preferably its UUID, along with a Relationship type.

There are four types of relationships: Power Source, Metering, Aggregation, and Functional Enablement.

* A Power Source Relationship is a relationship where one Energy Object provides power to one or more Energy Objects.  The Power Source Relationship gives a view of the physical wiring topology; for example, a data center server receiving power from two specific Power Interfaces from two different PDUs.

Note: A Power Source Relationship may or may not change as the direction of power changes between two Energy Objects.  The relationship may remain to indicate that the change of power direction was unintended or an error condition.

* A Metering Relationship is a relationship where one Energy Object measures power, energy, demand, or Power Attributes of one or more other Energy Objects.  The Metering Relationship gives the view of the Metering topology.  Meters can be placed anywhere in a power distribution tree.  For example, utility meters monitor and report accumulated power consumption of the entire building. Logically, the Metering topology overlaps with the wiring topology, as meters are connected to the wiring topology. A typical example is meters that clamp onto the existing wiring.

* An Aggregation Relationship is a relationship where one Energy Object aggregates Energy Management information of one or more other Energy Objects.  The Aggregation Relationship gives a model of devices that may aggregate (sum, average, etc.) values for other devices.  The Aggregation Relationship is slightly different compared to the other relationships, as this refers more to a management function.

* A Functional Enablement Relationship is a relationship where one Energy Object requires another Energy Object to be in an operational state for its own correct functioning, even though no energy flows between them and neither measures the other.  This relationship captures operational dependencies that are distinct from physical power supply or metering topology. For example, a line card (Line Processing Unit, LPU) that depends on a switch card (Switch Fabric Unit, SFU) to forward traffic.  The SFU does not power the LPU, does not meter it, and does not aggregate its energy measurements; the dependency is purely functional.  Without an explicit Functional Enablement Relationship, a controller that only understands Power Source, Metering, and Aggregation Relationships has no basis for concluding that powering off the SFU will disrupt the LPU's data-plane operation. The relationship is expressed as a symmetric pair in the YANG data model {{PowerAndEnergy}}: `enabled-by` (from the dependent toward the object it requires) and `enabling` (from the required object toward those that depend on it).

To prevent double counting in scenarios where one Energy Object provides power to another (e.g., PoE switch port to PoE endpoint):

Each Energy Object reports the Energy it receives and the Energy it provides; its consumption is the net value, received minus provided {{PowerAndEnergy}}.

Example: over one hour, a PoE switch port receives 10 Wh and provides 9 Wh to an endpoint (cable loss ignored):

- Port reports: total-energy-received = 10 Wh, total-energy-provided = 9 Wh (net: 1 Wh)
- Endpoint reports: total-energy-received = 9 Wh (net: 9 Wh)

Summing the net values (1 Wh + 9 Wh = 10 Wh) counts each watt-hour once. The Power Source Relationship between the port and the endpoint tells the Controller that the 9 Wh are the same Energy.

In some situations, it is not possible to discover the Energy Object Relationships, and an EnMS or administrator must manually set them.

## Power State Set

An Energy Object supports a set of Power States, its Power State Set.

A Power State describes a condition or mode of a device or component. While Power States are typically used for control, they may be used for monitoring only.

A device or component is expected to support at least one set of Power States consisting of at least two states: an on state and an off state.

The semantics of a Power State are specified by:

   * The functionality provided by an Energy Object in this state.

   * A limitation of the power that an Energy Object uses in this state.

   * A combination of the first two.

The semantics of a Power State should be clearly defined.  Limitation(curtailment) of the power used by an Energy Object in a state may be specified by:

   *  An absolute power value.

   *  A percentage value of power relative to the Energy Object's Nameplate Power.

   *  An indication of power relative to another Power State.  For example, specify that power in state A is less than in state B.

   *  For supporting Power State management, an Energy Object can provide statistics on Power States, such as the time spent in a Power State and the number of times it entered a Power State. These statistics are not part of {{PowerAndEnergy}}.


There are many existing standards describing device and component
Power States. The IANA "Power State Sets" registry {{?RFC7326}} lists the IEEE1621, DMTF, and EMAN Power State Sets.


## Power State Set Mapping and Intent

Defining and enforcing Power States can be challenging, because each Energy Object's technical capabilities must be mapped to high-level operational intents for energy-efficient operation. The following examples illustrate how an Energy Object's power-saving capabilities can be aligned with typical intents:

- running at reduced capacity during predictable low-demand periods;

- lowering energy use while maintaining required performance levels;

- operating at a reduced service level when the site is on a backup power source during a grid outage.

By expressing such intents, a controller can decide which Power State an Energy Object should enter at any given time and under what conditions.

### Capability Discovery

Identifying what Power States an Energy Object supports is crucial for onboarding and integration. Key discovery elements include:

- Whether the Energy Object supports multiple Power State Sets.
- Semantics and limitations of each state (e.g., absolute power, relative power).
- Transition characteristics, such as the time required to move between states.
- Energy Object-specific state transition constraints like frequency, which may limit energy-saving measures to avoid damaging the device/components.

{{CapabilityDiscovery}} addresses part of this list. It defines a YANG module, discoverable through the system capabilities mechanism of {{?RFC9196}}, that advertises for each hardware Component {{RFC8348}} the Power States the Component supports, identified by the Power State identities of {{PowerAndEnergy}} (additional Power State Sets can be defined as identities derived from the same base identity), the expected and maximum Power in each state, and the times to enter and exit each state relative to the on state. These capabilities are read from the running device over interface (d), and passed on to the EnMS over interface (a); before the device is deployed, they can be obtained from a YANG instance data file {{?RFC9195}} over interface (c). The Power values are static planning baselines, not measurements, and each Component reports its own values, excluding its child Components. Being capable of a low-power state does not make a Component eligible to enter it: eligibility is operator policy. Dependencies between Components are expressed by the Functional Enablement Relationship of {{PowerAndEnergy}}. Direct transitions between two low-power states, limits on transition frequency or duty cycle, relative Power, and the semantics of each Power State beyond its name are not covered.



### Intent Mapping

The goal of intent mapping is to translate Energy-Aware Intent into specific device/component configurations. For example:

- An intent like "reduce power consumption at low utilization" might map to a predefined low-power state.
- Controllers may interpret intents variably, e.g., "run at half capacity but be ready to scale up if needed."

This is comparable to intent mapping in YANG-based systems, from high-level Customer-Facing Services (CFS) to Resource-Facing Services (RFS) and ultimately to device-specific configurations.

### SLA Considerations

While saving energy, the device or component should not drop below a certain performance threshold or allow a certain service degradation. Based on this, two kinds of Service Level Agreements (SLAs) are associated with Power State behavior:

- Transition SLAs - e.g., the maximum time allowed to transition between states.
- Operational SLAs - e.g., device frequency or operational cycle limits that ensure long-term hardware health.

# Interfaces Usage Of the Framework

This section provides an overview of how the GREEN use cases described in {{GreenUseCases}} interact with the framework interfaces defined in this document.

Each use case is characterized by the sequence of framework interfaces it invokes to achieve energy-efficiency objectives.

## Mapping of Use Cases to Framework Interfaces

{{green-uc-interfaces-usage}} maps each GREEN use case to the framework interfaces and summarizes how these are used:

- The first line shows the interface sequences.
- The second line briefly describes the functional purpose of that flow.

The notation `a->b->c` represents the flow between framework components as described in {{fig-green-reference-model}}, where:

- (a), (d) Discovery and inventory
- (b) Aggregated GREEN metrics, Controller to EnMS
- (c) Static reference data (datasheets, certifications)
- (e) Device telemetry, device to Controller
- (f) Control
- (g) API service interface


|UC#| Use Case | Interfaces Usages |
|-|:-|:-|
|1| Incremental deployment | c; c->b; a->d->b->e |
| | of the GREEN Framework | 1,2: legacy; 3: GREEN WG support |
|2| Selective Reduction of | e->b->c->f |
| | Energy Consumption | monitor->metrics->control|
|3| Reporting on Lifecycle | c->g |
| | Management | metrics / metadata->API or report |
|4| Real-time Energy Metering | b->c |
| | of Virtualised NFs | monitor->metrics |
|5| Indirect Energy Monitoring| b->f |
| | & Control | monitor aggregate->control |
|6| Consideration of Other | c->g->b |
| | Domains for End-to-End | metrics->cross-domain API-> |
| | Metrics | monitoring |
|7| Dynamic Adjustment in | b->f->c |
| | Wireless Transport | observe->control->update metrics |
|8| Video Streaming Use Case | b->c->f |
| | | monitor->metrics->control |
|9| WLAN Network Energy Saving | b->f |
| | | monitor->control |
|10| Fixed Network Energy | b->f |
| | Saving | monitor->control |
|11| Energy Efficiency Network | a->b->c->f->g |
| | Management | discover->monitor->metrics-> |
| | | control->API |
|12| ISAC-enabled Energy-Aware | b->f |
| | Smart City Traffic Mgmt | monitor->control |
| | | (local and city-wide) |
|13| Double Accounting Open | c->g |
| | Issue | metrics / metadata->API |
|14| Energy Efficiency Under | b->f |
| | Power Shortage | monitor->control |
|15| Energy-Efficient Mgmt of | b->c->f |
| | AI Training Workloads | monitor->metrics->control |
|16| Network-level Cross Layer | b->c->f |
| | Energy Saving | monitor->metrics->control |
| | | (across layers) |
|17| AI Agents for Energy | b->c->f |
| | Efficiency Management | monitor->metrics->control |
{: #green-uc-interfaces-usage title="Use Cases Interfaces Usage"}

Use Case 1 (Incremental Deployment) illustrates how the usage of the framework interfaces evolves during the lifecycle of a network or device group, starting with legacy reporting, which is represented by 1=(c) and 2=(c -> b) and progressively incorporating GREEN-specific components 3=(a -> d -> b -> e).


# Use Case Implementation Requirements: Device vs. Controller Centric

This section analyzes the {{GreenUseCases}} to identify which capabilities require device-level implementation versus controller orchestration. This guides implementers on device feature priorities and operators on controller capabilities needed for effective energy management.

The framework distinguishes between two orthogonal concepts:

## Implementation Focus: Where Intelligence Resides

Device-Centric Use Cases require autonomous on-device decision-making:
- Example: UC 14 (Power Shortage) - Device must independently manage backup power transitions when network connectivity is lost.
- It might require local algorithms, minimal controller dependency, autonomous operation, etc.

Controller-Centric Use Cases require centralized orchestration and network-wide visibility:
- Example: UC 10 (Fixed Network Saving) - Controller predicts traffic patterns across devices and coordinates state changes.
- It requires cross-device coordination, centralized intelligence

Use Cases need both device capabilities and controller coordination:
- Example: UC 9 (WLAN Energy Saving) - Devices support power modes; controller coordinates AP groups to maintain coverage.

Who triggers telemetry is independent of implementation focus and follows YANG-Push {{?RFC8641}} patterns:

Controller-Initiated, or Dynamic Subscription {{?RFC8639}}:
- Controller establishes YANG-Push subscriptions to Energy Objects
- Device streams telemetry at specified intervals (periodic) or on change (event-driven)
- Centralized monitoring policy management

Device-Initiated, or Configured Subscription {{?RFC8639}}:
- The subscription is installed via configuration on the device, which initiates the connection to the receiver
- Persists across device reboots and transport interruptions
- Used for threshold crossings and hardware failures, typically with on-change updates
- Complements controller-initiated monitoring

Even device-centric use cases (autonomous operation) typically use controller-initiated telemetry (controller subscribes to observe device behavior). These concepts are independent.


| UC# | Use Case | Critical Capabilities |
|-|:-|:-|
| **Device-Centric** |||
| 14 | Power Shortage Management | Backup power awareness, autonomous operation |
| 1 | Incremental Deployment | Baseline metrics, certification reporting, capability discovery |
||||
| **Device + Controller** |||
| 4 | Virtualized NF Metering | HW-layer metering, VM correlation, real-time telemetry push |
| 9 | WLAN Energy Saving | PoE power modes, double counting, coordinated state transitions |
||||
| **Controller-Centric** |||
| 2 | Selective Energy Reduction | Traffic pattern analysis, coordinated sleep modes, global optimization |
| 3 | Lifecycle Reporting | External database integration, carbon factor correlation, metadata aggregation |
| 5 | Indirect Monitoring | PDU/meter integration, topology-aware aggregation, proxy measurement |
| 6 | Cross-Domain Metrics | Multi-domain API integration, double-accounting prevention, metric mapping |
| 7 | Dynamic Adjustment in Wireless Transport | Traffic-aware power adjustment, dynamic link control, pattern recognition |
| 8 | Video Streaming | Multicast optimization, cache placement, traffic engineering |
| 10 | Fixed Network Saving | pattern prediction, coordinated reconfiguration, AI/ML integration |
| 11 | Network-Wide Management | Centralized visibility, topology mapping, vendor-neutral aggregation |
| 12 | ISAC Smart City | Context-aware activation, city-wide coordination, sensing prioritization |
| 13 | Double Accounting Prevention | Metering topology awareness, relationship modeling, intelligent aggregation |
| 15 | AI Training Workloads | Energy-aware scheduling, data placement, East-West traffic optimization |
| 16 | Cross-Layer Saving | Multi-layer coordination (L0-L3), cross-layer state synchronization |
| 17 | AI Agents | AI-based analysis, automated energy-saving actions, continuous learning |
{: #uc-implementation-focus title="Use Case Implementation Focus"}


# Operational Considerations

## Measurement Accuracy Inheritance

The GREEN YANG data model {{PowerAndEnergy}} uses parent-inheritance for measurement accuracy: when a component does not explicitly report its data-source accuracy, the client determines the applicable accuracy by consulting the accuracy value reported by the parent Energy Object: following the "parent" leaf of the ietf-hardware component tree {{RFC8348}} towards the root, the first component that has an Energy Object. The Energy Object at the top of the tree has no parent and reports its accuracy explicitly {{PowerAndEnergy}}. This inheritance is the default of the device data model; the accuracy grouping of the "ietf-power-and-energy-types" YANG module defines no default, so that a module that reuses it, such as a Controller-side module, can set its own.

For example, a chassis containing line cards, each containing ports and power supply units. Each component in that tree has a "parent" leaf that identifies its containing component. Accuracy inheritance follows this same parent-child relationship: a line card that does not report its own accuracy inherits the accuracy reported by the chassis that contains it.

This design reduces telemetry volume, since components that share their parent's accuracy class need not transmit redundant accuracy metadata. Only components whose accuracy differs from their parent are required to report an explicit value.

Power and Energy magnitudes do not use inheritance: the GREEN YANG data model uses fixed units (milliwatts for instantaneous Power received and provided and for the Power Cap, milliwatt-hours for Energy received and provided), so no per-instance scale factor needs to be propagated or resolved.

## Telemetry Interval and Volume

The Energy counters of {{PowerAndEnergy}} are cumulative, so a longer YANG-Push {{?RFC8641}} period loses no Energy, only time resolution. Instantaneous Power is sampled at each update, so a longer period can miss short peaks. The period is therefore chosen per purpose: a long period suffices for Energy accounting and reporting, while detecting Power anomalies needs a shorter one. Power State changes are better reported with on-change updates, using a dampening period {{?RFC8641}} to limit the number of updates when a state changes repeatedly.

## Incomplete Coverage

Not every Component has an Energy Object, and the Power and Energy values of {{PowerAndEnergy}} are reported only when the device can measure them. A total obtained by summing the values reported by Components is complete only when every Energy Object in the relevant part of the hardware inventory {{RFC8348}} reports; otherwise it is a lower bound. A total taken at the supply side, from the Energy received or provided by all the Power Supplies of a device, or from a Meter upstream, does not depend on which Components report. Subtracting the Energy received by the reporting Components from the Energy provided by the Power Supplies that feed them gives the Energy not attributed to any reporting Component. The Controller can determine coverage by comparing the Energy Objects it receives with the hardware inventory, and needs to state the coverage, together with the accuracy of the values, when it reports an aggregate over interface (b).

## Manually Configured Relationships

Relationships that are configured manually, because they cannot be discovered, do not follow changes in the physical installation, such as re-cabling or the replacement of a Power Supply. A stale Metering Relationship leads to double counting or to missing Energy, and a stale Power Source Relationship can lead to a wrong control decision. Manually configured relationships need to be reviewed after any such change. Where a Meter measures a set of Energy Objects, a sudden and lasting change in the difference between the Meter value and the sum of the values reported by those Energy Objects indicates a stale or missing relationship.


# Security Considerations

The YANG data models used by this framework, {{PowerAndEnergy}} and {{CapabilityDiscovery}}, describe in their Security Considerations the secure transport, mutual authentication, and access control {{?RFC8341}} that apply to the data nodes they define. This section covers the security aspects of the framework architecture.

Controlling Power State and power supply of entities are considered highly sensitive actions, since they can significantly affect the operation of directly and indirectly connected devices.  Therefore, all control actions must be sufficiently protected through authentication, authorization, and integrity protection mechanisms.

Entities that are not sufficiently secure to operate directly on the public Internet do exist and can be a significant cause of risk, for example, if the remote control functions can be exercised on those devices from anywhere on the Internet.

The monitoring of energy-related quantities of an entity as addressed can be used to derive more information than just the received and provided energy; therefore, monitored data requires protection. This protection includes authentication and authorization of entities requesting access to monitored data as well as confidentiality protection during transmission of monitored data.  Privacy of stored data in an entity must be taken into account.  Monitored data may be used as input to control, accounting, and other actions, so integrity of transmitted information and authentication of the origin may be needed.

The Controller aggregates data from many devices, maintains the mapping between identifiers, and exercises control (f). A compromised Controller therefore affects every Energy Object it manages, and access to it needs the same protection as access to the devices.

Static reference data received over interface (c), such as datasheet or certification values, influences planning and reporting without involving any device. Its source needs to be authenticated and its integrity protected.

Relationships configured manually are a target: a false Metering Relationship causes double counting or hides consumption, and a false Power Source Relationship can lead a Controller to switch off a Power Supply it considers redundant.

Energy data feeds accounting and sustainability reporting, so its integrity, not only its confidentiality, needs protection against falsification.

With a configured subscription {{?RFC8639}}, the device sends telemetry to the configured receivers; a misconfigured receiver discloses that telemetry for as long as the subscription exists. Interface (g) exposes data and control to external consumers and requires its own authentication and authorization.

# IANA Considerations

This document has no IANA actions.

--- back

# TO DO and Open Issues

The following topics remain open for further discussion points:

## Mapping Intents to Device Settings
- Develop ways to translate high-level energy goals (like "save energy at low utilization") into actual device configurations.
- Create a standard method to describe this mapping across systems.

## Handling Transitions and Ensuring Safety
- Capability to power off individual components should be explicitly modeled in the Power State Set, and covered by {{PowerAndEnergy}}. Also to review recovery procedures and impact on dependent Energy Objects.
- Consider how long it takes for an Energy Object to switch power states.
- Recommendation to standardize a data model for safe limits on frequency or speed of transitions to prevent device/component's damage.
- Model SLAs that include both performance (e.g., transition time) and device safety (e.g., cycle limitations).

## East-West Traffic/Energy Metrics
- Recommendation to standardize a data model for new equipment interconnected East-West with optimized energy consumption.

# Acknowledgments
{:numbered="false"}

This framework takes into account concepts from the Energy MANagement(EMAN) Framework {{?RFC7326}}, authored by John Parello, Benoit Claise, Brad Schoening, and Juergen Quittek. The contribution of Luis M. Contreras to this document has been supported by the Smart Networks and Services Joint Undertaking (SNS JU) under the European Union's Horizon Europe research and innovation projects 6Green (Grant Agreement no. 101096925) and Exigence (Grant Agreement no. 101139120).


