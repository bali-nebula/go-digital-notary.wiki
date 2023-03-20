<img src="https://craterdog.com/images/CraterDog.png" width="50%">

### _\* \* \* NOTICE \* \* \*_
_This project is still under development and is for reference purposes only. If
you are interested in this project or have suggestions on how to improve it feel
free to contact us at [craterdog@gmail.com](mailto:craterdog@gmail.com)._

### [Overview](Home)
A document is a
[Go Component Framework](https://github.com/bali-nebula/go-component-framework/wiki/Home)
catalog component that is used to store information in the _Bali Nebula™_. The
stored information is formatted using
[Bali Document Notation™](https://github.com/bali-nebula/specifications/wiki/Language-Specification)
("Bali" for short) and can be easily parsed back into the same component.

_Click on a specific document type heading below to get design and implementation
details for that document type._

### [Records](Records)
A record is a component that captures the attributes about something in a way
that allows it to be stored and managed as a document in the Bali Nebula™.
Each record has a unique identification tag and version number to make it easy
to access from the Bali Nebula™. If there is a previous version of the record
with the same unique identification tag a [citation](Citations) to the previous
version of the record is included.

![Record](https://raw.githubusercontent.com/wiki/bali-nebula/go-digital-notary/docs/images/Record.jpg)

### [Citations](Citations)
A citation document is used to cite a record that has been published in the
Bali Nebula™. The citation contains a digital digest of the cited record which
can be used to verify that the record has not been tampered with.

![Citation](https://raw.githubusercontent.com/wiki/bali-nebula/go-digital-notary/docs/images/Citation.jpg)

### [Certificates](Certificates)
A certificate document captures the information about the public certificate
associated with a private notary key. Public certificates are published in the
Bali Nebula™ and are accessible to anyone or any process running on the
Internet.

![Certificate](https://raw.githubusercontent.com/wiki/bali-nebula/go-digital-notary/docs/images/Certificate.jpg)

### [Contracts](Contracts)
A contract document contains a component and a notary seal for the component
that is used to confirm the owner of the component and verify that the component
has not been tampered with.

![Contract](https://raw.githubusercontent.com/wiki/bali-nebula/go-digital-notary/docs/images/Contract.jpg)

### [Credentials](Credentials)
A credential document is used to authenticate a person or process with the Bali
Nebula™.

![Credential](https://raw.githubusercontent.com/wiki/bali-nebula/go-digital-notary/docs/images/Credential.jpg)

