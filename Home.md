<img src="https://craterdog.com/images/CraterDog.png" width="50%">

### _\* \* \* NOTICE \* \* \*_
_This project is still under development and is for reference purposes only. If
you are interested in this project or have suggestions on how to improve it feel
free to contact us at [craterdog@gmail.com](mailto:craterdog@gmail.com)._

### Welcome
The _Go Digital Notary_ project provides digital signing and validation
capabilities for documents managed by the _Bali Nebula™_ cloud-based operating
system. The documents are structured using
[Bali Document Notation™](https://github.com/bali-nebula/specifications/wiki/Language-Specification)
("Bali" for short) and contain notary seals that can be used to validate their
contents using the notary certificate associated with the notary key that was
used to sign the document.

![Pyramid](https://raw.githubusercontent.com/wiki/bali-nebula/go-digital-notary/docs/images/Pyramid.jpg)

As shown in the diagram above, the digital notary depends on the
[Go Component Framework](https://github.com/bali-nebula/go-component-framework/wiki/Home)
project that defines each of the entity types that are used to create documents.

### An Example Notarized Document
To whet your appetite, here is a short example document that has been notarized
and shows the general structure of the document itself as well as the attributes
that make up the notary seal:
```
[
    $document: [
        $timestamp: <2022-06-03T07:39:54>
        $consumer: "Derk Norton"
        $merchant: <https://www.starbucks.com/>
        $amount: 4.95($currency: $USD)
    ](
        $type: /bali/examples/Document/v1.2.3
        $tag: #B9CB1B2G6LR75LH47T41M95DWWKZ1YPP
        $version: v1
        $permissions: /bali/permissions/public/v1
    )
    $account: #1Z2ZMWT09STGQGV3PCB6WAD923AGL74V
    $protocol: v1
    $certificate: [
        $tag: #0VXY8QVDDZVYBMH9HBLA0VXF2PD70C9N
        $version: v1
        $protocol: v1
        $digest: '>
            V1++NoZHXv5RDhKQq0fxN5NsqEatS6t11oFGogOrBlEtKZFYNcVBh9MDfPvx
            s4TALkUZWmO7qdXUQDKeKV/q3Q
        <'
    ]($type: /bali/types/documents/Citation/v1)
    $signature: '>
        QOmEMoeR5SeWEZ6DXFBXahnuRdQPS6j1lyDnix15r3TEGX20U4Qg6OZldjbC
        SEv0FXGTYHqQGhpH1mqsGcv9Cg
    <'
]($type: /bali/types/documents/Contract/v1)
```

### In Summary
The [Go Component Framework](https://github.com/bali-nebula/go-component-framework/wiki/Home)
allows us, using Bali, to define documents that can capture an endless range of
information and processes. These documents can then be digitally notarized
(signed) using the [Go Digital Notary](Home) to certify who created the
document, and ensure that the document cannot be modified—accidentally or
otherwise—without the changes being detected.

To dive in deeper on the parts of the project that interest you most, click on
links listed in the side bar in the upper right corner [↗️](Home) of this page.
