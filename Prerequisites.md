The Responder3 project was created in a spirit to minimize the needed packages for the core components to run.
Sadly, there are some basic things that the target version of Python3 (3.7) does not have, and must be installed. See table below. The setup script should install these packages but in cases where direct Internet access is not applicable it's handy to have such list.
Obviously, for additional extensions one must install all required packages for the specific extension module, but that is not covered here.

Required additional packages (for the core):

| Package name  | Reason| Link |
| ------------- | ------------- | ------------- |
| ASN1Crypto    | ASN1 parsing | [ASN1Crypto](https://github.com/wbond/asn1crypto)  |
| oscrypto      | Platform independed crypo | [oscrypto](https://github.com/wbond/oscrypto)  |
| certbuilder      | Building and cloning SSL certs | [certbuilder](https://github.com/wbond/certbuilder)  |
|websockets|Clinet-server functionality| [websockets](https://github.com/aaugustin/websockets)  |
|rsa|RSA encryption in pure python| [rsa](https://stuvel.eu/rsa)  |
|bson|BSON for MongoDB| [bson](https://github.com/py-bson/bson)  |