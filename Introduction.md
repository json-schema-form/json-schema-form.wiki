JSON Schema Form(JSF) is a concept where JSON Schema and a form format are combined to define user interfaces.

The JSF standard defines the common components and interactions that all user interfaces share, like buttons, selectors and so forth. It does not include things like styling, initialisation and other implementation-dependent things. 

To understand why **it is so great**, we need to break things down and understand why its parts are great. And why combining them is even greater.

# What is great with JSON Schema?

JSON Schema is used for basically the same reasons as XML schema, to define a data structure and its validation rules. This is very useful in organisations where you want to ensure that data looks the same everywhere and to make sure that incoming and outgoing data adheres to these rules. 

But it is also useful inside applications for the different reasons, one is that it allows for a decoupling of the data structures. At least to a degree. Increasing that degree is what JSON Schema form is about.
 
The bet with JSON Schema is that it covers sufficient ground to handle most use cases. Yes, for very advanced use cases, like huge XBRL taxonomies for stuff like the [Solvency II insurance reporting framework](https://eiopa.europa.eu/regulation-supervision/insurance/reporting-format), XML Schema is the better choice.

But while JSON Schema has fewer features, it is far easier to understand, use and implement.

# So what is great with adding a form definition format?

Well, the combination is the thing:

1. In json-schema-form concept, the form definition is used to define the user interface shown when a user interacts with the data model. This is the last degree of decoupling the data structures from the application logic.

2. If an application has multiple interfaces, the same UI definitions may be used in several places. It can be in a web application (angular-schema-form, react-schema-form) but also server side or in desktop application (planned ports delphi-schema-form and laravel-schema-form).

3. It is possible to *really* minimize development times by creating a shared resource of schemas and input forms that everyone may share, similar to [schema.org](https://schema.org/). There templates and forms that are regulated by standards may be maintained. A project to create such a resource for json-schema-form is [on the way](/json-schema-form/json-schema-form-repository).

# How does it look?

Well, why not try it yourself. A great resource is the demo pages for one of the implementations:
* angular-schema-form (bootstrap): http://schemaform.io/examples/bootstrap-example.html
* react-schema-form (in beta, material): http://networknt.github.io/react-schema-form/

There you can select different example combinations and edit and validate both the schema, the form and the model (the data).

# Ok, you got me, what now?

You select an port and look in the documentation for it on usage and implementation.

After you got that going, you will probably want to head over to the [[format reference documentation|Documentation]] to figure out how you generate the interface you want.

It is then possible that you want to style and customize even further and also use some of the add-ons. And then you will head back to the documentation of the chosen implementation. With regards to add-ons, for example, angular-schema-form has been around longest and [have quite the list by now](http://schemaform.io/#third-party-addons), but the [[other ports|ports]] will likely amass some as well, given time. 

# The organisation

The JSON Schema form organisation is [[running several projects|Current-projects]] associated with the standard and its implementation.