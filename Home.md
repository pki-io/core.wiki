# Road Map

1. Get feedback from community. Solidify and document architecture. Threat modelling. Repeat.
2. Decide on an language and other implementation details
3. Code, test, release. Repeat.

# Design Notes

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
Pros and cons compared to alternatives? What do they do well, what needs to be better?

* [EJBCA](http://www.ejbca.org/)
* Configuration Management (e.g. Puppet, Chef, Ansible, Salt)
* Custom PKI
* https://sslmate.com/

# People
* zeroXten - Sysadmin that codes ("devops"). Mostly does stuff in Ruby and bash, has worked with PHP, Perl, Python and other stuff before. Timezone is GMT.
* voteblake - TODO
* thanasisk - TODO
