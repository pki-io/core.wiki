# API Specification Version 1 (draft)

## General

### Problems

* Incomplete
* Lots and lots of calls and signature verifications. Trying to be paranoid for now.
* This spec is badly formatted and inconsistent
* Steps might be missing
* Missing basic stuff like creating a CA and Admin users vs Org

### Security

* All service comms over HTTPS with PFS
* Horton Principle

### Authentication Headers

* X-API-ID (aka ENTITY-ID)
* X-API-KEY

## API path auth

/entity/:id/public/*

 * all authenticated entities can read
 * authenticated owner can read and write

/entity/:id/private/*

 * only authenticated owner can read and write

/entity/:id/queue

 * all authenticated entities can write
 * only authenticated owner can read and write

# Flows

This is following the flow diagram on http://pki.io

## 0a - Create CA (unchained)

### 1 - admin

Given:

* NAME
* TAGS

Steps:

1. Generate self-signed root CA
2. Read TAGS
3. Add cert, private key and tags to document
4. Encrypt and Sign document
5. Upload document

## 0b - Create Signing Cert (chained)

### 1 - admin

Given:

* NAME
* TAGS
* Parent cert and key

Steps:

1. Generate CSR
2. Sign with parent key
3. Add cert, private key and tags to document
4. Encrypt and sign document
5. Upload document

## 0c - Create pairing key

### 1 - admin

Given:

* ORG-PRIVATE-SIG-KEY
* ORG-PUBLIC-ENC-KEY
* TAGS (e.g. --tags blah on command line)

Steps:

1. Generate PAIRING-ID and PAIRING-KEY
2. Read TAGS
3. Generate AES key RANDOM-KEY
4. Generate AES iv RANDOM-IV
5. POST /entity/ORG-ID/private/pairing/PAIRING-ID

Body:

    {
      'version': 1,
      'type': 'pairing'
      'encrypted-key': ENC(ORG-PUBLIC-ENC-KEY, RANDOM-KEY),
      'cipher-mode': 'aes-cbc-128',
      'iv': RANDOM-IV,
      'encrypted-payload': E(RANDOM-IV, RANDOM-KEY, pairing),
      'signature': SIG(ORG-PRIVATE-SIG-KEY, ABOVE DATA)
    }

where

    pairing = {
      'version': 1,
      'type': 'pairing-data',
      'id': PAIRING-ID,
      'key': PAIRING-KEY,
      'tags': TAGS,
      'signature': SIG(ORG-PRIVATE-SIG-KEY, ABOVE DATA)
    }
  

## 1 - Bootstrap new server

### 1 - client

Given:

* PAIRING-ID
* PAIRING-KEY
* ORG-ID
* ORG-PUBLIC-SIG-KEY
* Service HTTPS signing cert (org?)

Steps:

1. POST /register

### 2 - api 

Steps:

1. Generate new API-ID and API-KEY
2. save API-ID and API-KEY + usage-state^
3. return

Body:

    { id: API-ID, key: API-KEY }

^ used to cleanup created but never used keys. E.g. expire after 24 hours. General concern for DoS here, perhaps per client IP rate limiting etc?

### 3 - client

Steps:

1. save API-ID (ENTITY-ID) and API-KEY
2. POST /entity/ORG-ID/queue

Body:

    {
      'version': 1,
      'type': 'registration',
      'id': API-ID,
      'pairing-id': PAIRING-ID,
      'public-signing-key': PUBLIC-SIG-KEY,
      'public-encryption-key': PUBLIC-ENC-KEY,
      'hmac': HMAC(PAIRING-KEY, ABOVE DATA)
    }

1. Generate N CSRs + keys
2. Save private keys
3. For each CSR
4. POST /entity/ENTITY-ID/public/csrs

Body:

    { 
      'version': 1, 
      'type': 'csr', 
      'id': ENTITY-ID,
      'csr': CSR, 
      'signature': SIG(ENTITY-PRIVATE-SIG-KEY, ABOVE DATA)
    }


## 2 - Register new server

### 1 - admin
 
Steps:

1. GET /entity/ORG-ID/queue
2. GET /entity/ORG-ID/private/pairing/PAIRING-ID
3. verify signature
4. decrypt AES key
5. decrypt pairing data

This gives us PAIRING-ID, PAIRING-KEY, TAGS

1. verify hmac using pairing key
2. verify version
3. read type
4. decrypt AES key
5. decrypt registration

For each TAG in TAGS

1. POST /entity/ORG-ID/public/tags/TAG

Body:

    {
      'version': 1,
      'type': 'entity-tags'
      'id': ENTITY-ID,
      'tag': TAG,
      'signature': SIG(ORG-PRIVATE-SIG-KEY, ABOVE DATA)
    }

????? atomic / concurrency?

Upload registration details

1. POST /entity/ENTITY-ID/queue

Body:

    {
      'version': 1,
      'type': 'registered',
      'payload': payload,
      'signature': SIG(ORG-PRIVATE-SIG-KEY, ABOVE DATA)
    }

where

    payload = {
      'version': 1,
      'type': 'entity-keys',
      'id': ENTITY-ID,
      'public-signing-key': PUBLIC-SIG-KEY,
      'public-encryption-key': PUBLIC-ENC-KEY,
      'tags': TAGS,
      'signature': SIG(ORG-PRIVATE-SIG-KEY, ABOVE DATA)
    }

### 2 - client

GET /entity/ENTITY-ID/queue

1. read ORG-PUBLIC-SIG-KEY from file system
2. verify signature
3. check version
4. read type
5. verify payload
6. POST /entity/ENTITY-ID/public/keys

Body:

    {
      'version': 1,
      'type': 'entity-keys'
      'id': ENTITY-ID,
      'public-signing-key': PUBLIC-SIG-KEY,
      'public-encryption-key': PUBLIC-ENC-KEY,
      'tags': TAGS,
      'signature': SIG(ORG-PRIVATE-SIG-KEY, ABOVE DATA)
    }

## 3 - Sign CSRs

### 1 - admin

Given:

* ORG-ID
* TAGS

Steps:

1. For each TAG in TAGS
2. GET /entity/ORG-ID/public/tags/TAG

Response:

    [
      { ... 'type': 'entity-tag' ...},
      { ... 'type': 'entity-tag' ...},
      { ... 'type': 'ca-tag' ...},
      { ... 'type': 'ca-tag' ...},
    ]

1. For each returned result
2. verify signature
3. check version
4. check type is 'ca-tag'
5. verify TAG
6. read CA-ID from id field
7. GET /entity/ORG-ID/private/ca/CA-ID

Response:

    {
      'version': 1,
      'type': 'ca',
      'id': CA-ID,
      'encrypted-key': ENC(ORG-PUBLIC-ENC-KEY, RANDOM-KEY),
      'cipher-mode': 'aes-cbc-128',
      'iv': RANDOM-IV,
      'encrypted-payload': E(RANDOM-IV, RANDOM-KEY, ca_data),
      'signature': SIG(ORG-PRIVATE-SIG-KEY, ABOVE DATA)
    }

where

    ca_data = {
      'version': 1,
      'id': CA-ID
      'type': 'ca_data',
      'certificate': CA-CERTIFICATE,
      'private_key': CA-PRIVATE-KEY,
      'signature': SIG(ORG-PRIVATE-SIG-KEY, ABOVE DATA)
    }


1. check type is 'entity-tag'
2. read ENTITY-ID from id field
3. HEAD /entity/ENTITY-ID/public/cert/CA-ID
4. If not found: GET /entity/ENTITY-ID/public/keys

Response:

    {
      'version': 1,
      'type': 'entity-keys'
      'id': ENTITY-ID,
      'public-signing-key': PUBLIC-SIG-KEY,
      'public-encryption-key': PUBLIC-ENC-KEY,
      'tags': TAGS,
      'signature': SIG(ORG-PRIVATE-SIG-KEY, ABOVE DATA)
    }

1. verify signature
2. check version
3. check ENTITY-ID
4. read PUBLIC-SIG-KEY
5. GET /entity/ENTITY-ID/public/csrs

Response:

    { 
      'version': 1, 
      'id': ENTITY-ID,
      'type': 'csr', 
      'csr': CSR, 
      'signature': SIG(ENTITY-PRIVATE-SIG-KEY, ABOVE DATA)
    }

1. verify signature using PUBLIC-SIG-KEY
2. check version
3. check ENTITY-ID
4. read CSR
5. decrypt ca_data
6. read certificate and private_key
7. sign CSR as CERTIFICATE
8. POST /entity/ENTITY-ID/queue

Body:

    {
      'version': 1,
      'type': 'certificate',
      'id': ENTITY-ID,
      'certificate': CERTIFICATE,
      'signature': SIG(ORG-PRIVATE-SIG-KEY, ABOVE DATA)
    }

## 4 - Download certs

### 1 - client

1. GET /entity/ENTITY-ID/queue
2. read ORG-PUBLIC-SIG-KEY from file system
3. verify signature
4. check version
5. read type
6. read and install CERTIFICATE

This ignores any metadata about how to install the certificate. That should be determined by the CA.
