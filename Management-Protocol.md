# Document Format

JSON object with the following fields

* scope: required, string containing the general scope of the document
* version: required, integer version number
* type: required, string containing document type
* options: required, string, array or hash of additional document metadata
* body: required, string, array or hash of document body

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

# Protocol Functions

## Verify document

Given a basic protocol document such as:

    {
      "scope": "pki.io",
      "version": 1,
      "type": "test-message",
      "options": "",
      "body": ""
    }

1. Read version, abort if it is missing
2. Verify version is an integer or abort
3. Verify version is known or abort

For version 1

1. Read scope, abort if it is missing
2. Verify scope is known or abort
3. Read type, abort if it is missing
4. Verify type is known or abort
5. Read options, abort if it is missing
6. Verify options is a string, array or hash, else abort
7. Read body, abort if it is missing
8. Verify body is a string, array or hash, else abort

Further options and body validations will depend on type.

## Sign document

Given a document and signing mode such as "sha256+rsa":

    {
      "scope": "pki.io",
      "version": 1,
      "type": "test-message",
      "options": "",
      "body": ""
    }

Add the signature mode to the options:

    {
      "scope": "pki.io",
      "version": 1,
      "type": "test-message",
      "options": {
        "signature_mode": "sha256+rsa"
      },
      "body": ""
    }

The JSON must then be minimised by removing superfluous whitespace and new lines:

    {"scope":"pki.io","version":1,"type":"test-message","options":{"signature_mode":"sha256+rsa"},"body":""}

Generate a base64 encoded signature on the above string using the specified signature mode:

    XliZj8WmA8DFxAfXK3IbwXtYZ5rnm5epvp/qBcsgSpmB+qRwj79qv513B9lR\nSRSmrtO6cnHYimZs/3fDaX/hE3nxFaM1DaUowj9Dh0D5idoqfpQzdupE4MxM\nV36VPVF+b9ZjUTDa9Wn3UiOD/tZgHc1VWl6yQHGIO4PBpf/TjvCCRIJGzdi4\nbLoz3qJK42oT5WpnjLFD2EBMlZQqNcd88OFH8whN0yht1CClG5l96M7W0dhJ\naywHWwO0Y5iF9UiMlNG5jGCnuM6skhgQoWjtknLvpA0Cx8fHx1SAMzBnh9vl\nVyKZrLBGSt5nAe976mN3BxZxbUvhMT3ku/vmNUbciw==

Add the signature to the document:

    {
      "scope": "pki.io",
      "version": 1,
      "type": "test-message",
      "options": {
        "signature_mode": "sha256+rsa"
        "signature": "XliZj8WmA8DFxAfXK3IbwXtYZ5rnm5epvp/qBcsgSpmB+qRwj79qv513B9lR\nSRSmrtO6cnHYimZs/3fDaX/hE3nxFaM1DaUowj9Dh0D5idoqfpQzdupE4MxM\nV36VPVF+b9ZjUTDa9Wn3UiOD/tZgHc1VWl6yQHGIO4PBpf/TjvCCRIJGzdi4\nbLoz3qJK42oT5WpnjLFD2EBMlZQqNcd88OFH8whN0yht1CClG5l96M7W0dhJ\naywHWwO0Y5iF9UiMlNG5jGCnuM6skhgQoWjtknLvpA0Cx8fHx1SAMzBnh9vl\nVyKZrLBGSt5nAe976mN3BxZxbUvhMT3ku/vmNUbciw=="
      },
      "body": ""
    }


## Verify signed document

Given a signed document such as:

    {
      "scope": "pki.io",
      "version": 1,
      "type": "test-message",
      "options": {
        "signature_mode": "sha256+rsa"
        "signature": "XliZj8WmA8DFxAfXK3IbwXtYZ5rnm5epvp/qBcsgSpmB+qRwj79qv513B9lR\nSRSmrtO6cnHYimZs/3fDaX/hE3nxFaM1DaUowj9Dh0D5idoqfpQzdupE4MxM\nV36VPVF+b9ZjUTDa9Wn3UiOD/tZgHc1VWl6yQHGIO4PBpf/TjvCCRIJGzdi4\nbLoz3qJK42oT5WpnjLFD2EBMlZQqNcd88OFH8whN0yht1CClG5l96M7W0dhJ\naywHWwO0Y5iF9UiMlNG5jGCnuM6skhgQoWjtknLvpA0Cx8fHx1SAMzBnh9vl\nVyKZrLBGSt5nAe976mN3BxZxbUvhMT3ku/vmNUbciw=="
      },
      "body": ""
    }

Read the mode, in this case "sha256+rsa"

Extract the signature:

    XliZj8WmA8DFxAfXK3IbwXtYZ5rnm5epvp/qBcsgSpmB+qRwj79qv513B9lR\nSRSmrtO6cnHYimZs/3fDaX/hE3nxFaM1DaUowj9Dh0D5idoqfpQzdupE4MxM\nV36VPVF+b9ZjUTDa9Wn3UiOD/tZgHc1VWl6yQHGIO4PBpf/TjvCCRIJGzdi4\nbLoz3qJK42oT5WpnjLFD2EBMlZQqNcd88OFH8whN0yht1CClG5l96M7W0dhJ\naywHWwO0Y5iF9UiMlNG5jGCnuM6skhgQoWjtknLvpA0Cx8fHx1SAMzBnh9vl\nVyKZrLBGSt5nAe976mN3BxZxbUvhMT3ku/vmNUbciw==

And remove the signature field:

    {
      "scope": "pki.io",
      "version": 1,
      "type": "test-message",
      "options": {
        "signature_mode": "sha256+rsa"
      },
      "body": ""
    }

The JSON must then be minimised by removing superfluous whitespace and new lines:

    {"scope":"pki.io","version":1,"type":"test-message","options":{"signature_mode":"sha256+rsa"},"body":""}

Verify the above string using the base64 decoded signature extracted above.

If valid, verify the document.

## Encrypt document

Given a document and encryption mode such as "aes-cbc-256+rsa":

    {
      "scope": "pki.io",
      "version": 1,
      "type": "test-message",
      "options": "",
      "body": ""
    }

Generate the required inputs for the symmetric algorithm, in this case a 256 bit key and 128 bit IV.

The JSON must then be minimised by removing superfluous whitespace and new lines:

    {"scope":"pki.io","version":1,"type":"test-message","options":"","body":""}

Encrypt the JSON using the symmetric algorithm and base64 encode:

    1gHUvtEFhIRxE8ac/kid+QZvzbZAvsAm5W23Ri4ofElHiSMkaXoR2hMJG9HQ\nWI2K1Tct2jTuca27mzgB3N+SkN+Cg8hKZHK3GMQZvPToFU3lIHy0AXLh2fVO\nyrgJw7pX

Create a container document and add the encryption mode and base64 encoded inputs to the options. Set the body to the encrypted base64 data above:

    {
      "scope": "pki.io",
      "version": 1,
      "type": "test-message",
      "options": {
        "encryption_mode": "aes-cbc-256+rsa",
        "encryption_iv": "dABcpT1TSAuDz9sXXLK4Qw=="
      }
      "body": "1gHUvtEFhIRxE8ac/kid+QZvzbZAvsAm5W23Ri4ofElHiSMkaXoR2hMJG9HQ\nWI2K1Tct2jTuca27mzgB3N+SkN+Cg8hKZHK3GMQZvPToFU3lIHy0AXLh2fVO\nyrgJw7pX"
    }

For each recipient, encrypt the symmetric key using the recipient public key and add base64 encoded values to a keys hash under options.

    {
      "scope": "pki.io",
      "version": 1,
      "type": "test-message",
      "options": {
        "encryption_mode": "aes-cbc-256+rsa",
        "encryption_iv": "dABcpT1TSAuDz9sXXLK4Qw==",
        "keys": {
          "recipient_id_1": "WMEDGzrj420/MANW7e4krZLdmmIFOox6QHyxb80xjs1QM+7Ov+GsMS0MGiCP\nKcph1BtHPKO8Sm4zfRt+C0k5i+3GG9wtFOBVgjhJ7eXTlwqwfpiRoGzouO5P\ntUkTgOgh6ZZYGhOFBiQeS6mQSNOFEtOpA0NQamQ0/K1TeDB0veBk8v5lEkAJ\nVctt9ECcYEze6sEEdJWe0Fz5Q959nSt/hRYtLDXBW//KE2b3H/q53GPxDf70\n3chvAlSUp/5/TfscRAyPPB4uF3XXSb1dVtLQs2Zkbfk8WDC37tVvcBR82Jma\n35zadxidzwJwQth5LDQHlgsGF+GCLJ/T7uX6hVScxg==",
          "recipient_id_2": "dL4K3KTAcDX6wpBIP+ZfT6pzs2Rv3oXv3TsH9TvBy+YFasmTevJpLazx2GqV\neXY3mNPMMOv68Ux7jJHY8pRyLG5sEMvYB+pHGZfR6PjjyFoXmXCWouV6TlAz\nNACe6L4mjMBxL7U8j88aWMNyWK84pDrgAkk9/yFmutEQaOYmPYUoX0ZGP0W1\n89t5PAprTqVVkE3ggvwImq5TN1D0s3n1qq0t6E4M4ARRv1LXNT5Lo/6nu3wI\nWduUmQ7X93b9REHUMfLt1pc3E6VqKzPSXq3HcfIX7KUeG5Mse6ihVPqDMtqM\nt9t+TE1lCgQd1YiU1b/uSHeF/tQovwWWC4qXRM2wIg==",
          ...
        }
      }
      "body": "1gHUvtEFhIRxE8ac/kid+QZvzbZAvsAm5W23Ri4ofElHiSMkaXoR2hMJG9HQ\nWI2K1Tct2jTuca27mzgB3N+SkN+Cg8hKZHK3GMQZvPToFU3lIHy0AXLh2fVO\nyrgJw7pX"
    }

The above container document **MUST** then be signed.

## Decrypt document

Given a signed and encrypted document, verify the signature then verify the document to give:

    {
      "scope": "pki.io",
      "version": 1,
      "type": "test-message",
      "options": {
        "encryption_mode": "aes-cbc-256+rsa",
        "encryption_iv": "dABcpT1TSAuDz9sXXLK4Qw==",
        "keys": {
          "recipient_id_1": "WMEDGzrj420/MANW7e4krZLdmmIFOox6QHyxb80xjs1QM+7Ov+GsMS0MGiCP\nKcph1BtHPKO8Sm4zfRt+C0k5i+3GG9wtFOBVgjhJ7eXTlwqwfpiRoGzouO5P\ntUkTgOgh6ZZYGhOFBiQeS6mQSNOFEtOpA0NQamQ0/K1TeDB0veBk8v5lEkAJ\nVctt9ECcYEze6sEEdJWe0Fz5Q959nSt/hRYtLDXBW//KE2b3H/q53GPxDf70\n3chvAlSUp/5/TfscRAyPPB4uF3XXSb1dVtLQs2Zkbfk8WDC37tVvcBR82Jma\n35zadxidzwJwQth5LDQHlgsGF+GCLJ/T7uX6hVScxg==",
          "recipient_id_2": "dL4K3KTAcDX6wpBIP+ZfT6pzs2Rv3oXv3TsH9TvBy+YFasmTevJpLazx2GqV\neXY3mNPMMOv68Ux7jJHY8pRyLG5sEMvYB+pHGZfR6PjjyFoXmXCWouV6TlAz\nNACe6L4mjMBxL7U8j88aWMNyWK84pDrgAkk9/yFmutEQaOYmPYUoX0ZGP0W1\n89t5PAprTqVVkE3ggvwImq5TN1D0s3n1qq0t6E4M4ARRv1LXNT5Lo/6nu3wI\nWduUmQ7X93b9REHUMfLt1pc3E6VqKzPSXq3HcfIX7KUeG5Mse6ihVPqDMtqM\nt9t+TE1lCgQd1YiU1b/uSHeF/tQovwWWC4qXRM2wIg==",
          ...
        }
      }
      "body": "1gHUvtEFhIRxE8ac/kid+QZvzbZAvsAm5W23Ri4ofElHiSMkaXoR2hMJG9HQ\nWI2K1Tct2jTuca27mzgB3N+SkN+Cg8hKZHK3GMQZvPToFU3lIHy0AXLh2fVO\nyrgJw7pX"
    }

Read the encryption mode, then the appropriate key for the recipient and use the private key to decrypt the symmetric key.

Read the remaining base64 decoded symmetric algorithm inputs, in this case the IV.

Use the symmetric algorithm and inputs to decrypt the base64 decoded body:

    {"scope":"pki.io","version":1,"type":"test-message","options":"","body":""}

# pki.io documents

### CA document

    {
      "scope": "pki.io",
      "version": 1,
      "type": "ca-document",
      "options": {
        "source": "123",
        "signature_mode": "sha256+rsa",
        "signature": "abc"
      },
      "body": {
        "tags": [ .. ],
        "certificate": "xxx",
        "private-key": "yyy"
      }
    }

**type**: "ca-document"

**options**

* source: required, ORG source ID
* signature: required, ca-document must be signed
* signature_mode: required

**body**

* tags: required, array of tag strings (can be empty)
* certificate: required, base64 encoded X.509 certificate
* private-key: required, base64 encoded RSA private key

### CA container document

    {
      "scope": "pki.io",
      "version": 1,
      "type": "ca-container",
      "options": {
        "encryption_mode": "aes-cbc-256+rsa",
        "encryption_iv": "xxx",
        "destination": [
          "dest1", "dest2", "dest3"
        ],
        "encryption_keys": {
          "dest1": "key1",
          "dest2": "key2",
          "dest3": "key3"
        },
        "source": "123",
        "signature_mode": "sha256+rsa",
        "signature": "abc"
      },
      "body": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx=="
    }

**type**: "ca-container"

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
        "signature_mode": "sha256+rsa",
        "signature": "abc"
      },
      "body": {
        "tags": [ .. ],
        "pairing-id": "xxx",
        "pairing-key": "yyy"
      }
    }

**type**: "pairing-document"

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
        "encryption_mode": "aes-cbc-256+rsa",
        "encryption_iv": "xxx",
        "destination": [
          "dest1", "dest2", "dest3"
        ],
        "encryption_keys": {
          "dest1": "key1",
          "dest2": "key2",
          "dest3": "key3"
        },
        "source": "123",
        "signature_mode": "sha256+rsa",
        "signature": "abc"
      },
      "body": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx=="
    }

**type**: "pairing-container",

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

**type**: "client-registration-document"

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
        "signature_mode": "sha256+rsa",
        "signature": "abc"
      },
      "body": {
        "id": "def",
        "tags": [ .. ],
        "public-signing-key": "xxx",
        "public-encryption-key": "yyy"
      }
    }

**type**: "client-document"

**options**

* source: required, ORG source ID
* signature: required, client-document must be signed
* signature_mode: required

**body**

* id: required, string containing client ID
* tags: required, array of tag strings (can be empty)
* public-signing-key: required, base64 encoded public signing RSA key
* public-encryption-key: required, base64 encoded public encryption RSA key

### CSR document

    {
      "scope": "pki.io",
      "version": 1,
      "type": "csr-document",
      "options": {
        "source": "123",
        "signature_mode": "sha256+rsa",
        "signature": "abc"
      },
      "body": {
        "csr_id": "xxx",
        "csr": "aaaaaaaaaa=="
      }
    }

**type**: "csr-document"

**options**

* source: required, client source ID
* signature: required, csr-document must be signed
* signature_mode: required

**body**

* csr_id: required, string containing an ID linking a CSR to its private key
* csr: required, string containing base64 encoded X.509 CSR

### Certificate document

    {
      "scope": "pki.io",
      "version": 1,
      "type": "certificate-document",
      "options": {
        "source": "123",
        "signature_mode": "sha256+rsa",
        "signature": "abc"
      },
      "body": {
        "certificate_id": "xxx",
        "certificate": "bbbbbbbbbbbb=="
      }
    }

**type**: "certificate-document"

**options**

* source: required, ORG source ID
* signature: required, certificate-document must be signed
* signature_mode: required

**body**

* certificate_id: required, string containing an ID linking to the CSR and private key
* certificate: required, string containing base64 encoded X.509 certificate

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

# Document flows

![Document Flows](https://raw.githubusercontent.com/wiki/pki-io/pki.io/images/document_flows.png)

Description is roughly:

1. Admin stores CA Container for later. All admins can read and write. Everyone else no access.
2. Admin stores Pairing Container for later. All admins can read and write. Everyone else no access.
3. Client puts Registration Document in a queue for Org. An admin picks up request later. Client write, admin read.
4. Admin puts Client Document in a queue for Client. The client picks up later. Admin write, client read.
5. Client stores Client Document for later. Client can read write, everyone else read only.
6. Client stores CSR Document for later in a queue. Admin "pops" a document off. Client can read and write, admin can
'pop'. A pop means the document is unavailable to anyone else (read and delete).
7. Admin reads Client Document. Client read write, everyone else read.
8. Admin reads CA Container. Only admins can read and write.
9. Admin puts Certificate Document on a queue for client to read later. Admin write, client read.

Hmmm

    What                Source      Owner         Source Perms      Owner Perms       Other Perms         Type
    ---------------------------------------------------------------------------------------------------------------------
    CA Container        Org         Org           CRUD              CRUD              X                   Private storage
    Pairing Container   Org         Org           CRUD              CRUD              X                   Private storage
    Registration doc    Client      Org           C                 CP                C                   Receive queue
    Client document     Org         Client        C                 CP                C                   Receive queue
    Client document     Client      Client        CRUD              CRUD              R                   Public storage
    CSR document        Client      Client        CP                CP                P (admin only?)     ?????
    Certificate doc     Org         Client        C                 CP                C                   Receive queue

Perms: 

* C - Create
* R - Read
* U - Update
* D - Delete
* P - POP (atomic Read + Delete)

CSR document is a bit funny. Client could put it on an Org queue, but it would need to be scoped to the client. If 100 clients all had 5 CSRs, then the admin queue would 500 items on it. The admin would need a way to know which document belonged to which client. Or the client could put it in some sort of queue belonging to the client, but then the Org would have to pop a CSR document off which would need to be an atomic read+delete. This would also need to be restricted to the Org as allowing any authenticated user to pop would result in a DoS. Admins would need to pop the message off the queue as they would be authorised to and it would mean that general items such as CSRs could be used by multiple Orgs.


Multiple Orgs???????????????????? Different profiles...

    [some org]
    org_id = xxxxxxxxxxxxxxxxxxxxxxxxx
    org_signing_key = /path/to/signing_key
    org_encryption_key = /path/to/encryption_key

    [another org]
    org_id = yyyyyyyyyyyyyyyyyyyyyyy
    org_signing_key = /path/to/other/signing_key
    org_encryption_key = /path/to/other/encryption_key



**Objects**

* Entity (e.g. Root, Root CA, HR CA)
* Admin (special type of entity)
* Client (special type of entity)

Rules: 

* Admin can CRUD all objects
* Client can only register itself (as type client)
* Entity cannot perform CRUD on objects

Tree structure? Each object has a parent and admins can CRUD on all objects at and below their level. So, Root admins can CRUD everything, but a WebOps admin would only be able to CRUD WebOps enttiy, CA and clients etc.
