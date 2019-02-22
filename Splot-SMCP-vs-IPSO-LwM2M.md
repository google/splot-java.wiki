This page is a work-in-progress elaborating on the differences between Splot/SMCP and IPSO/LwM2M.

## SMCP Vs LwM2M

[LwM2M](https://www.omaspecworks.org/what-is-oma-specworks/iot/lightweight-m2m-lwm2m/) is a CoAP-based client-to-server protocol with well-defined schema-based interfaces to “smart objects”. The resources of these objects may be read, changed, or observed. [OMA SpecWorks](https://www.omaspecworks.org/) has published schemas and definitions for dozens of categories of devices ("[IPSO Smart Objects](http://www.omaspecworks.org/develop-with-oma-specworks/ipso-smart-objects/)"), and these schemas are what are used by LwM2M. 

LwM2M is largely defined in terms of a client/server model, where clients register with servers that control and monitor them. Sensors and actuators are LwM2M clients that register with a LwM2M server. That server then manages that sensor or actuator.

This is a fundamentally different approach from SMCP, where there is no strict client/server roles—although applications built on top of SMCP may define such roles if that makes sense.

Much like LwM2M, SMCP uses CoAP and will support DTLS and OSCORE.

The IPSO Smart Objects schemas focus largely on defining the properties exposed by objects and what actions can be performed on them. Features like scenes, groups, and access controls are defined in limited ways and security interactions are seemingly out-of-scope.

The Splot Object Model (SOM), upon which SMCP is based, addresses these issues by way of introducing a relatively simple general-purpose object framework upon which advanced features like groups and scenes can be built. For groups in particular, the resulting implementation is capable of using multicast in a way that LwM2M doesn’t seem to be able to easily take advantage of.

Additionally, the flexibility that allows the SOM to efficiently represent groups and scenes can also be used to implement other mechanisms, such as managing irrigation program controls, notification managers, etc.
In IPSO, all classes, interfaces, properties, and actions are referenced by number, which increases the burden of initially getting developers up to speed. The Splot Object Model uses short textual identifiers which are somewhat easier to grasp and memorize than integers. This helps make the Splot Object Model somewhat more user friendly to developers.

Transitions between attribute values (such as you might want for lighting) are defined per-object in IPSO instead of being a general concept that can be applied to all attributes. This makes it confusing how to best transition different sorts of devices simultaneously.

The SOM equivalent of a object is called a [functional endpoint](https://github.com/google/splot-java/blob/master/doc/splot-object-model-intro.md#functional-endpoints), or FE. FEs can be nested to contain one or more categories of child FEs. These child FEs are first-class citizens in the SOM, and can be controlled, monitored, or added to groups just like any other FE. This mechanism is a fundamental part of the flexibility of the SOM, and there appears to be no equivalent in IPSO.

In IPSO/LwM2M, objects are collections of resources, which are individual attributes. Some level of polymorphism seems to be implemented via the use of [reusable **resources**](http://openmobilealliance.org/wp/OMNA/LwM2M/LwM2MRegistry.html#resources), which are single attributes with defined characteristics.

In the SOM, Functional Endpoints are composed of one or more **traits**, which are named collections of related properties and methods. Traits provide FEs with polymorphism. For example, a smart light bulb might implement the base trait, on/off trait, level trait, and power traits to provide for the ability to describe the name/manufacturer of the light, turn the light on and off, adjust the light's brightness, and monitor the light's power usage. Some traits enable features that affect the properties of other traits, such as the transition trait or the scene trait. A named sets of required-to-implement traits and properties is called a **trait profile**, which an FE can advertise in its metadata.

## Supported Value Types

Value Type | SOM | LwM2M
----|--|------
Booleans | YES | YES
Integers | YES | YES
Floats | YES | YES
Strings | YES | YES
Opaque data | YES | YES
Timestamps | YES, as integers | YES
Object Link | YES, via URLs | YES
Big Integers | YES | As Opaque
Dictionaries | YES | As Opaque?
Arrays | YES | As Opaque?
NULL | YES | ?

## Supported operations on value-based properties/methods/resources

Operation | SOM | LwM2M
---|---|--------
Get/Read | YES | YES
Set/Write | YES | YES
Increment/Decrement | YES | NO?
Toggle | YES | NO?
