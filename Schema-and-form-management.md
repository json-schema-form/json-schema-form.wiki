# Background

A problem with any JSF implementation that grows beyond a certain size will be what to do with all the schemas and forms.

# Storage

There are basically two ways to store schema files and forms, in files and in databases.

## Files
A good reason to store structural information in files is that it is easy to distribute and manage using the same mechanisms the rest of the system uses. Usually, the schemas and forms are coupled to specific versions of the system, so it is often natural to distribute. 
However even if that is not so, for example when the schemas are organisation-wide, a good reason is that one can track them using proper version management.

The simplest way to store each item is to name each form after what it is, for example:

In
```
user.json
user_form.json
client.json
client_form.json
car_form.json
````

However, when the number or forms increase, it is often start to be really difficult to find good names, and also, it becomes slightly cumbersome.


## Databases

Not done yet.



# Referencing