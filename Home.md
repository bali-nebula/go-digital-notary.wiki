<img src="https://craterdog.com/images/CraterDog.png" width="30%">

⚠️
_This project is still under development and is for reference purposes only. If
you are interested in this project or have suggestions on how to improve it feel
free to contact us at [craterdog@gmail.com](mailto:craterdog@gmail.com)._

## Welcome
This project provides digital signing and validation capabilities for documents
defined using the
[go-bali-documents](https://github.com/bali-nebula/go-bali-documents/wiki/Home)
project.

![Pyramid](https://raw.githubusercontent.com/wiki/bali-nebula/go-digital-notary/docs/images/Pyramid.jpg)

Every document can be formatted as a canonical UTF-8 string using
[Bali Document Notation™](https://github.com/bali-nebula/go-document-notation/wiki/Language-Specification)
("Bali" for short). A string in this format is called a _document_. It is
actually the canonical [UTF-8 encoded bytes](https://en.wikipedia.org/wiki/UTF-8)
for the document that are signed by a [digital notary](Home).

![Overview](https://raw.githubusercontent.com/wiki/bali-nebula/go-digital-notary/docs/images/Overview.jpg)

## An Example Notarized Document
To whet your appetite, here is a short example transaction component that has
been notarized and shows the general structure of the component itself, as well
as the additional attributes that make up the _notary seal_:
```
[
    $content: [
        $timestamp: <2025-10-11T21:00:56.800>
        $consumer: "Derk Norton"
        $merchant: <https://www.starbucks.com/>
        $amount: 7.95(
            $currency: $USD
        )
    ](
        $type: /bali/examples/Transaction/v1.2.3
        $tag: #BCASYZR1MC2J2QDPL03HG42W0M7P36TQ
        $version: v1
        $permissions: /bali/permissions/Public/v3
        $previous: none
    )
    $account: #8MNP5WY9SV2TG1GCL0GPR2L96X8754MZ
    $timestamp: <2025-10-11T21:00:56.807>
    $notary: [
        $tag: #BDBK83JS4YDAZJKAT9D646Z3PAXY4SXJ
        $version: v1
        $algorithm: "SHA512"
        $digest: '>
            sA0XXuqmJesroK5py29GyuovYP2Zv9BoemeVFc2/rB9QNyBNrAIh23gCTYSh
            8kAidILEBOyPSW5bUOnZW+mMrQ
        <'
    ](
        $type: /bali/types/notary/Citation/v3
    )
    $seal: [
        $algorithm: "ED25519"
        $signature: '>
            3aW1JKOv3nGFA5NiL6bV4rDggcmoiCRwfZVcq9j75mngrYQ15KujH3TEr365
            AM59Kp2fQDXQgm0bF/bAipBQBw
        <'
    ](
        $type: /bali/types/notary/Seal/v3
    )
](
    $type: /bali/types/notary/Document/v3
)
```

## In Summary
The [go-bali-documents](https://github.com/bali-nebula/go-bali-documents/wiki/Home)
project allows us to define documents that can capture an endless range of
information and processes. These documents can then be digitally notarized
(signed) using a [digital notary](Home) to certify who created the document, and
ensure that the document cannot be modified—accidentally or otherwise—without
the changes being detected.

To dive in deeper on the parts of the project that interest you most, click on
links listed in the side bar in the upper right corner [↗️](Home) of this page.
