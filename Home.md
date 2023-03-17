<img src="https://craterdog.com/images/CraterDog.png" width="50%">

### _\* \* \* NOTICE \* \* \*_
_This project is still under development and is for reference purposes only. If
you are interested in this project or have suggestions on how to improve it feel
free to contact us at [craterdog@gmail.com](mailto:craterdog@gmail.com)._

### Welcome
The _Go Digital Notary_ project provides digital signing and validation capabilities for
documents managed by the
_Bali Nebula™_ cloud-based operating system. The documents are structured using
[Bali Document Notation™](https://github.com/bali-nebula/specifications/wiki/Language-Specification)
("Bali" for short) and contain notary seals that can be used to validate their contents
using the notary certificate associated with the notary key that was used to sign the document.

![Pyramid](https://raw.githubusercontent.com/wiki/bali-nebula/go-digital-notary/docs/images/Pyramid.jpg)

### An Example Document
To whet your appetite, here is a short example document that demonstrates the
use of some of the more common component types available in the framework:
```
[
    $document: [
        $timestamp: <2022-06-03T07:39:54>
        $consumer: "Derk Norton"
        $merchant: <https://www.starbucks.com/>
        $amount: 4.95($currency: $USD)
    ](
        $type: /bali/examples/Document/v1.2.3
        $tag: #G2RBJVPV8V0TF6Z36CQDN6HSGLMN8G0D
        $version: v1.2
        $permissions: /bali/permissions/public/v1
    )
    $account: #FBZ963L01J6DPTRWVBVC05NXHHSS4PGZ
    $protocol: v1
    $certificate: [
        $tag: #KA8QRFVPC2T84WBPWYB14R420DMSKFAG
        $version: v1
        $protocol: v1
        $digest: '>
            A1bw0cuJzx/LT7UdPS/3gDcQHQRfKj9aoCL5f2moxYpN5GVXiQnQYkO0pseN
            QtBT4/xVi4KpFuAyBZiUtIMMvA
        <'
    ]($type: /bali/types/documents/Citation/v1)
    $signature: '>
        quwsjr2ARsZ6GU7s/vWUoUqiDfw5UoFoE3v47JixEkoFExfVjhTJ+Nyw18Vh
        kFk3xKWgjXJ5NAmSuj2p+0S2Bw
    <'
]($type: /bali/types/documents/Contract/v1)
```

### In Summary
TBD...

To dive in deeper on the parts of the project that interest you most, click on
links listed in the side bar in the upper right corner [↗️](Home) of this page.
