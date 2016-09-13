# Background

A problem with any JSF implementation that grows beyond a certain size will be what to do with all the schemas and forms.

# Storage

There are basically two ways to store schema files and forms, in files and in databases.

## Files
A good reason to store structural information in files is that it is easy to distribute and manage using the same mechanisms the rest of the system uses. Usually, the schemas and forms are coupled to specific versions of the system, so it is often natural to distribute. 
However even if that is not so, for example when the schemas are organisation-wide, a good reason is that one can track them using proper version management.

The simplest way to store each item is to name each form after what it is, for example:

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
```
node/node.json
node/user.json
node/client.json
log/event.json
common/types.json
````

The forms become a little more difficult. The reasons for this is:
* A schema can have several forms
* One may want to specify some forms for many schemas (
node/node/default.json
node/user/default.json
node/user/sparse.json
node/user/credentials.json
node/client/default.json
node/client/.json
log/event/default.json
common/types/default.json
## Databases

Not done yet.



# Referencing