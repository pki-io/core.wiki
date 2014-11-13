# Document Format

JSON object with the following fields

* scope: required, string containing the general scope of the document
* version: required, integer version number
* type: required, string containing document type
* options: optional, string, array or hash of additional document metadata
* body: optional, string, array or hash of document body

Example:

    {
      "scope": "pki.io"
      "version": 1,
      "type": "test-message",
      "options": {
        "expires": "2014-12-10 00:00:00"
      },
      "body": "This is a test"
    }

## pki.io documents

**Notes**

* container - A container document is an informal term used to describe a document containing another document. A container can also contain another container
* signatures - Signatures **must** be taken on all the whole, complete document with the exception of the signature field
* encryption - Encrypted payloads must be set as the string body of a container document

### CA document

    {
      "scope": "pki.io",
      "version": 1,
      "type": "ca-document",
      "options": {
        "source": "123",
        "signature_mode": "rsa",
        "signature": "abc"
      },
      "body": {
        "tags": [ .. ],
        "certificate": "xxx",
        "private-key": "yyy"
      }
    }

type: "ca-document"

**options**

* source: required, ORG source ID
* signature: required, ca-document must be signed
* signature_mode: required

**body**

* tags: required, array of tag strings (can be empty)
* certificate: required, base64 encoded X.509 certificate
* private-key: required, base64 encoded RSA private key

## CA container document

    {
      "scope": "pki.io",
      "version": 1,
      "type": "ca-container",
      "options": {
        "encryption_mode": "aes-cbc-128",
        "encryption_iv": "xxx",
        "destination": [
          "dest1", "dest2", "dest3"
        ],
        "encryption_keys": [
          "key1", "key2", "key3"
        ],
        "source": "123",
        "signature_mode": "rsa",
        "signature": "abc"
      },
      "body": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx=="
    }

type: "ca-container",

**options**

* encryption_mode: required, string specifying encryption mode
* encryption_iv: required, base64 encoded IV
* destination: required, array of destination IDs
* encryption_keys: required, array of symmetric key encrypted with dest public key
* source: required, ORG source ID
* signature: required, ca-container must be signed
* signature_mode: required

**body**

* string containing encrypted ca-document

### Pairing document

    {
      "scope": "pki.io",
      "version": 1,
      "type": "pairing-document",
      "options": {
        "source": "123",
        "signature_mode": "rsa",
        "signature": "abc"
      },
      "body": {
        "tags": [ .. ],
        "pairing-id": "xxx",
        "pairing-key": "yyy"
      }
    }

type: "pairing-document"

**options**

* source: required, ORG source ID
* signature: required, pairing-document must be signed
* signature_mode: required

**body**

* tags: required, array of tag strings (can be empty)
* pairing-id: required, string of pairing id
* pairing-key: required, string of pairing key

### Pairing container document

    {
      "scope": "pki.io",
      "version": 1,
      "type": "pairing-container",
      "options": {
        "encryption_mode": "aes-cbc-128",
        "encryption_iv": "xxx",
        "destination": [
          "dest1", "dest2", "dest3"
        ],
        "encryption_keys": [
          "key1", "key2", "key3"
        ],
        "source": "123",
        "signature_mode": "rsa",
        "signature": "abc"
      },
      "body": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx=="
    }

type: "pairing-container",

**options**

* encryption_mode: required, string specifying encryption mode
* encryption_iv: required, base64 encoded IV
* destination: required, array of destination IDs
* encryption_keys: required, array of symmetric key encrypted with dest public key
* source: required, ORG source ID
* signature: required, pairing-container must be signed
* signature_mode: required

**body**

* string containing encrypted pairing-document

### Client registration document

    {
      "scope": "pki.io",
      "version": 1,
      "type": "client-registration-document",
      "options": {
        "source": "123",
        "signature_mode": "hmac-sha256",
        "signature": "abc"
      },
      "body": {
        "pairing-id": "456",
        "public-signing-key": "xxx",
        "public-encryption-key": "yyy"
      }
    }

type: "client-registration-document"

**options**

* source: required, client source ID
* signature: required, client-registration-document must be signed
* signature_mode: required, HMAC using pairing-key

**body**

* pairing-id: required, string containing pairing-id
* public-signing-key: required, base64 encoded public signing RSA key
* public-encryption-key: required, base64 encoded public encryption RSA key

### Client document

    {
      "scope": "pki.io",
      "version": 1,
      "type": "client-document",
      "options": {
        "source": "123",
        "signature_mode": "rsa",
        "signature": "abc"
      },
      "body": {
        "id": "def",
        "tags": [ .. ],
        "public-signing-key": "xxx",
        "public-encryption-key": "yyy"
      }
    }

type: "client-document"

**options**

* source: required, ORG source ID
* signature: required, client-document must be signed
* signature_mode: required

**body**

* id: required, string containing client ID
* tags: required, array of tag strings (can be empty)
* public-signing-key: required, base64 encoded public signing RSA key
* public-encryption-key: required, base64 encoded public encryption RSA key

# Protocol Functions

## Verify document

Given a basic protocol document such as:

{
  "scope": "pki.io",
  "version": 1,
  "type": "test-message",
}

## Sign document


## Verify signed document


## Encrypt document

## Decrypt document

# Protocol Flows

## Basic components

![Create Document](https://raw.githubusercontent.com/wiki/pki-io/pki.io/images/create_document.png)
![Sign Document](https://raw.githubusercontent.com/wiki/pki-io/pki.io/images/signdocument.png)
![Encrypt Document](https://raw.githubusercontent.com/wiki/pki-io/pki.io/images/encryptdocument.png)

## Create CA

![Create CA Unchained](https://raw.githubusercontent.com/wiki/pki-io/pki.io/images/create_ca_unchained.png)

## Create Pairing Key

![Create Pairing Key](https://raw.githubusercontent.com/wiki/pki-io/pki.io/images/create_pairing_key.png)

## Register New Server

![Register New Server](https://raw.githubusercontent.com/wiki/pki-io/pki.io/images/register_server.png)

## Sign CSRs

![Sign CSRs](https://raw.githubusercontent.com/wiki/pki-io/pki.io/images/sign_csrs.png)






