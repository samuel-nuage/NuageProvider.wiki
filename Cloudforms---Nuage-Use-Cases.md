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
These operations are for creating, updating and deleting network elements
* EMS managed: Default neutron implementation will be able to handle CRUD operations
* Nuage managed: Shim layer will alter the neutron calls to add Nuage specific information to the CRUD operations

### Direct VSD operations
Nuage Network Provider will expose APIs to perform CRUD operations on Nuage managed network elements
* Through EMS: As discussed above, the operations through EMS will be handled by the Shim layer
* Through Cloudforms - outside of EMS context: The same Nuage APIs will be exposed to Cloudforms that can be executed to perform the CRUD operations.