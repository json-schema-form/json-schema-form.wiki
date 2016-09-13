# Background

A problem with any JSF implementation that grows beyond a certain size will be what to do with all the schemas and forms.

# Storage

There are basically two ways to store schema files and forms, in files and in databases.

## Files
A good reason to store structural information in files is that it is easy to distribute and manage using the same mechanisms the rest of the system uses. 

Usually, the schemas and forms are coupled to specific versions of the system, so it is often natural to distribute them together

However even if that is not so, for example when the schemas are organisation-wide, a good reason is that one can track them using proper version management.

The simplest way to store each item is to name each schema and form after what it is, for example:

```
node.json
nodeUser.json
nodeUserForm.json
nodeClient.json
nodeClientForm.json
logEvent.json
logEventForm.json
commonTypes.json
````
Here, the schemas define nodes in a tree (all inheriting from `node.json`), log events and the common types used by all in `commonTypes.json`.

However, when the number or forms increase, it is often start to be really difficult to find good names, and also, it becomes slightly cumbersome to reference, and some other things. 

A common solution is, if we first look at the schemas, is to use a file structure:
```files
node/node.json
node/user.json
node/client.json
log/event.json
common/types.json
```

The forms become a little more difficult. The reasons for this are:
* A schema can have several forms
* One may want to specify one form for many schemas 
* It must be easy to name forms and associate them with schemas

So here is one solution; this is how the [Optimal Framework](https://github.com/OptimalBPM/of/tree/master/schemas/namespaces/of) does it:

```
node/node/default.json
node/user/default.json
node/user/sparse.json
node/user/credentials.json
node/client/default.json
node/client/marketing.json
log/event/default.json
common/types/default.json
```

This way it is easy to [associate one or more forms with a schema](https://github.com/OptimalBPM/of/tree/master/forms/namespaces/of).

The position and name of each file holds two pieces of information:
* `node/user/` means that the form is associated with the `node/user.json`-schema
* `default.json` means it is the "default" form. 

So `node/user/sparse.json` means it is the "sparse" form for the `node/user.json`-schema.
It can be called any thing, but in this case "sparse" may for example be just a shallow overview of a user. "full" could be all fields. It is just to name the form, it could be any name. 
However, it could be a good idea to always have a `default` form.


## Databases

Not done yet.

(It is the authors understanding that the ["Light" framework](https://github.com/networknt/light) uses a database based solution)


# Referencing

Another problem is referencing to schemas and forms. According to the standard, just referring to files work, like `file://folder/schema.json`, obviously, but at some point one is likely to want to use a more advanced storage model. For example, it is likely that one want to cache schemas and forms in memory for quicker access. 

## Namespaces


It could them be a good thing to use another method in the URI, something like "ref". Like `ref://folder/schema.json`.


This section will describe implementing namespaces, and the implementation described is the one for
[Optimal Framework](https://github.com/OptimalBPM/of). 

A schema reference in that implementation looks like this:
`ref://of.node.user`

If OF, plugins can add namespaces, and `of` is the main namespace. `node` means it is a node in the main entity tree and `user` means it defines the information for a user.

So when I, in the admin interface, want to edit a user, I click the user in the tree, which loads the document from the database:

1. I look for a schemaRef field, sees that it is `ref://of.node.user`
1. I use that to look in the cache (which is a dict) to load the schema

But I also need the relevant form, which i fetch from the form cache:

1. I know I want to show the "default" form in the UI
1. I know the schemaRef is `ref://of.node.user`
1. I have namespaces loaded as dicts, one for each namespace
1. I load the namespace, and looks in it for the "default" form.

Combined, it looks like this:
```javascript
theData = loadDataFromBackend()
schemaReference = theData['schemaRef'] // schemaReference = 'ref://of.node.user'
theSchema = schemaCache[schemaReference]
theForm = formCache[schemaReference]['default']
```

And then I have data, a schema and a form and a working UI.

