###Overview
General data model, which can store all information generated during the operation of a classic organization. This includes all manufacturer, retailer and service companies (or government units) which operation can be defined and described within a **GOODS** (we want to sell or we supply) – **CLIENT** (we work for) - **RESOURCE** (we possess for the task) triangle.

It is located between the applications, surfaces that are using and creating the data and the real data storage layer. It defines logical objects: data is stored in these freely defined attributes and in relations between them. Its flexible structure allows defining new properties or assigning events to our objects.

The number of objects is minimal, their structure is simple. It has an easy to learn, perspicuous and usable logic. However it is capable to store the required data in structures. It ensures the possibility to attach defined type features of any kind to each object and also makes the objects linkable to each other arbitrarily.

The data model is independent from data storage layer. In the functions of implementation the concrete data storage can be realized by any optional method or device but as a main requirement the user of the data model must not sense this at all.

###Objects
Such **pre-defined functional roles** which can have any type of attributions, events can be attached to them as well as their elements can be attached to elements of other objects.

[[https://github.com/nervatura/nervatura/blob/master/public/images/nom.png|width=325px|height=259px]]

####Base objects
**CUSTOMER** - all external partners of the company, including the buyer, consumer and supplier side

**PRODUCT** - all raw materials, semi-finished and end-products that are related to our activity (as customer or vendor), produced by us as a manufacturer or offered as service

**TOOL, EMPLOYEE, PLACE** resources which are available for executing the activity and they contribute to it. These can be human resources (EMPLOYEE), material devices, tools, machines (TOOL) or financial, potentially infrastructural conditions such as warehouses, bank account, petty cash (PLACE)

####Features
All data that **describes a given object**, we want to attach to it as information. Some of them are pre-defined but further ones can freely be defined for any of the objects.

_When using the Nervatura Data Interface (NDI) a feature of an object which has not existed before- is automatically generated when the first value is given. If we create a new feature in this way then its type is unidentifiable thus it will be automatically text. However by defining the exact type of certain features, we could easily ensure that the stored data is correct._

By using the **DEFFIELD** object we can define data storage features for other objects. Besides the classical data types (bool, integer, float, date, string, notes) these can contain list of values (valuelist), url links (urlink) or references to concrete components of other objects (customer, product, tool, employee, etc.).

_When using NDI, values of features defined in this way can be set in the object component with the name of the feature and can be queried as well._

Through the **FIELDVALUE** object every defined feature of components of all objects can be queried.

####Events
**Extended, generally time and interval bound object features.** With the help of events we can make the static features of an object into dynamic so the feature of a given component is able to take various values at different times. An event can also be valid for a period of time, so having a start and an end date. Optional number of supplementary data of a given object can be attached to it as well as it can be grouped.

We can manage the events through the **EVENT** object. Beside the base object we can also assign events to projects.
