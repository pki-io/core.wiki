# Command Line Arguments

admin (first vs subsequent admins?)
  * init ENTITY - initialises admin. Creates basic config, generates keys etc.
    * ENTITY - Entity ID the admin has control over
  * revoke ID - revokes an admin's access but doesn't delete the admin
    * ID - Admin ID

entity
  * new NAME - adds a new Entity
    * NAME - Name of entity (e.g. Org)
    * --offline - Private keys are to be stored offline
    * --parent - Entity ID of parent (used to tier entities)
  * remove ID - removes an Entity
    * ID - Entity ID to remove

ca
  * new NAME - adds a CA (Sub-CA)
    * NAME - Name/Subject of CA or Sub-CA
    * --tags - List of tags the CA applies to
    * --parent - CA ID of parent (tiered CAs)
  * remove ID - removes a CA (Sub-CA)
    * ID - CA ID to remove
  * rotate ID - Regenerate keys and deploy CA to all clients
    * ID - CA ID to rotate
  * freeze ID - Prevent further actions on CA
    * ID - CA ID to freeze
  * revoke ID - Used in the event of a CA compromise
    * ID - CA ID to revoke

client
  * new IP - adds a client
    * --tags - List of tags to apply to agent
  * remove ID - removes a client
    * ID - Client ID to remove
  * rotate ID - Regenerate client keys
    * ID - Client ID to rotate
  * freeze ID - Prevent further actions on client
    * ID - Client ID to freeze
  * revoke ID - Used in the event of a client compromise
    * ID - Client ID to revoke

api
  * status - check health/connectivity to configured API service

# Classes

## Document

* PKI_IO::Document
* PKI_IO::Document::CA < PKI_IO::Document
* PKI_IO::Document::CAContainer < PKI_IO::Document
* PKI_IO::Document::Pairing < PKI_IO::Document
* PKI_IO::Document::PairingContainer < PKI_IO::Document
* PKI_IO::Document::ClientRegistration < PKI_IO::Document
* PKI_IO::Document::Client < PKI_IO::Document
* PKI_IO::Document::CSR < PKI_IO::Document
* PKI_IO::Document::Certificate < PKI_IO::Document

## Entity

* PKI_IO::Entity
* PKI_IO::Entity::Admin < PKI_IO::Entity
* PKI_IO::Entity::Client < PKI_IO::Entity
* PKI_IO::Entity::CA < PKI_IO::Entity (e.g. Root, HR)
* PKI_IO::Entity::Unit < PKI_IO::Entity (e.g. Root, Org, WebOps)

## X.509

* PKI_IO::X509
* PKI_IO::X509::Certificate < PKI_IO::X509
* PKI_IO::X509::CSR < PKI_IO::X509
* PKI_IO::X509::CA < PKI_IO::X509