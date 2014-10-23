# Road Map

1. Get feedback from community. Solidify and document architecture. Threat modelling. Repeat.
2. Decide on an language and other implementation details
3. Code, test, release. Repeat.

# Community / Development

Options for working together, communicating etc.

* Trello - https://trello.com/b/SopVsLeb/pki-io
* Google Groups - https://groups.google.com/forum/#!forum/pki_io
* IRC - #pki.io on Freenode
* This wiki

# Design Notes

## Use cases

### Admin-driven push

Ie. no API service boxes. Suitable for individuals, small organisations

    $ pki.io agent new 172.16.1.1 --tags app_server --no-service
      SSHing to 172.16.1.1 ... DONE
      Installing agent software ... DONE
    
      ** Note: not running agent as a service **
    
      Generating agent keys ... DONE
      Registering agent ... DONE
      Looking for CAs for tags 'app_server'. Found:
        * customer_db
        * search_api
      Copying 2 CSRs from agent ... DONE
      Signing CSR for 'customer_db' CA ... DONE
      Signing CSR for 'search_api' CA ... DONE
      Copying 2 certs to agent ... DONE
      Deploying certs ... DONE
      Finsihed.
    $
    
### Admin-driven pull

API service, but no admin service

    $ pki.io agent new 172.16.2.1 --tags app_server
      SSHing to 172.16.2.1 ... DONE
      Installing agent software ... DONE
      Generating agent keys .... DONE
      Registering agent ... DONE
      Disconnecting from agent ... DONE
      Looking for CAs for tags 'app_server'. Found:
        * customer_db
        * search_api
      Downloading 2 CSRs for agent ........................................... DONE
      Signing CSR for 'customer_db' CA ... DONE
      Signing CSR for 'search_api' CA ... DONE
      Uploading certs to API ... DONE
      Finished

### Fully automated

API service and admin service

## Architecture

* Comms secured by TLS (with PFS)?
* Authentication and authorization using encryption and signing keys separate to any CA keys. Also includes separation of signing and encryption.

### Data formats?

* JSON
* YAML
* Other?

### API service

Igoring API-level AAA, it could literally be RabbitMQ for passing encrypted or public data around and Cassandra for persistent storage. Redis could probably be used too. Web API would give an level of abstraction (e.g. allow a change of backend without updating clients) and could allow "application" level AAA.

### Objects?

CRUD on

* Servers (agents)
* Admins
* CAs
* Root
* Org
* Certs (and CSRs)
* Tags


## Threat Modelling

* Attack on pairing
* Attack on new server
* Attack on existing server
* Compromised API service
* Compromised Admin

## Language

Discussion around possible implementation languages.
* Ruby
* Python
* Perl
* Node/JS
* Go
* Rust
* Other?



# Alternatives
Pros and cons compared to alternatives? What do they do well, what can we do better?

* [EJBCA](http://www.ejbca.org/)
* Configuration Management (e.g. Puppet, Chef, Ansible, Salt)
* Custom PKI
* https://sslmate.com/

# People
* zeroXten - Sysadmin that codes ("devops"). Mostly does stuff in Ruby and bash, has worked with PHP, Perl, Python and other stuff before. Timezone is GMT.
* voteblake - TODO
* thanasisk - TODO
