[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
a digital notary uses one or more [security modules](Security-Module) to perform
the digital signing and validation of documents containing Bali Document Notation™.

It maintains a private notary key and a citation to the corresponding public
notary certificate which is publically available from the Bali Nebula™.  These
are used to generate a notary seal for a document that certifies its validity
and allows others to verify that validity using the cited public notary
certificate.

![SSM UML Diagram](https://raw.githubusercontent.com/wiki/bali-nebula/go-digital-notary/docs/images/SsmSha512ClassDiagram.jpg)

![HSM UML Diagram](https://raw.githubusercontent.com/wiki/bali-nebula/go-digital-notary/docs/images/HsmEd25519ClassDiagram.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of a digital notary.

```go
```
[Try it out in the Go Playground...]()
