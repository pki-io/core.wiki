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

### Signed pairing document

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

* source: required, source entity ID
* signature: required, pairing-document must be signed
* signature_mode: required

**body**

* tags: required, array of tag strings (can be empty)
* pairing-id: required, string of pairing id
* pairing-key: required, string of pairing key

### Encrypted pairing container document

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
* source: required, source ID
* signature: required, pairing-document must be signed
* signature_mdoe: required

**body**

* string containing encrypted pairing document

# Protocol Flows

## Basic components

![Create Document](https://raw.githubusercontent.com/wiki/pki-io/pki.io/images/create_document.png)
![Sign Document](https://raw.githubusercontent.com/wiki/pki-io/pki.io/images/signdocument.png)
![Encrypt Document](https://raw.githubusercontent.com/wiki/pki-io/pki.io/images/encryptdocument.png)

## Create CA

![Create CA Unchained](https://raw.githubusercontent.com/wiki/pki-io/pki.io/images/create_ca_unchained.png)

## Create Pairing Key

![Create Pairing Key](https://raw.githubusercontent.com/wiki/pki-io/pki.io/images/create_pairing_key.png)






