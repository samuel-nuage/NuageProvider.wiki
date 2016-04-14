# Nuage Use Cases for Cloudforms

Terms used:
CRUD - Create, Read, Update, Delete operations
Shim layer - EMS specific Nuage implementation for extending neutron implementation for neutron operations as well as collecting inventory 

## Use cases for Operations
When an EMS is integrated with Nuage, the following operations will be modified to work with Cloudforms.
All CRUD (Create, Read, Update, Delete) operations are explained below with specific operations for updating VSD directly.

### Read
Read is saving network elements inventory in the database that can be viewed through the UI and can be used for selecting object for create, update and delete operations.
* EMS specific inventory: Default neutron implementation will be able to fetch the EMS specific inventory
* EMS + Nuage managed inventory: Default neutron implementation + Shim layer call into Nuage to fetch Nuage managed inventory as well.

### Create/Update/Delete
### Direct VSD operations