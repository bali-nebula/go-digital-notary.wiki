<img src="https://craterdog.com/images/CraterDog.png" width="50%">

⚠
_This project is still under development and is for reference purposes only. If
you are interested in this project or have suggestions on how to improve it feel
free to contact us at [craterdog@gmail.com](mailto:craterdog@gmail.com)._

### Welcome
The _Go Digital Notary_ project provides digital signing and validation
capabilities for components defined using the
[Go Component Framework](https://github.com/bali-nebula/go-component-framework/wiki/Home).

![Pyramid](https://raw.githubusercontent.com/wiki/bali-nebula/go-digital-notary/docs/images/Pyramid.jpg)

Every component can be formatted as a canonical UTF-8 string using
[Bali Document Notation™](https://github.com/bali-nebula/specifications/wiki/Language-Specification)
("Bali" for short). A string in this format is called a _document_. It is
actually the canonical [UTF-8 encoded bytes](https://en.wikipedia.org/wiki/UTF-8)
for the document that are signed by the [Go Digital Notary](Home).

![Overview](https://raw.githubusercontent.com/wiki/bali-nebula/go-digital-notary/docs/images/Overview.jpg)

### An Example Notarized Document
To whet your appetite, here is a short example transaction component that has
been notarized and shows the general structure of the component itself, as well
as the additional attributes that make up the _notary seal_:
```
[
    $component: [
        $timestamp: <2022-06-03T07:39:54>
        $consumer: "Derk Norton"
        $merchant: <https://www.starbucks.com/>
        $amount: 4.95($currency: $USD)
    ](
        $type: /bali/examples/Record/v1.2.3
        $tag: #2FACW01HDC0BQDFBA3NAQ8SWWJWMRCPA
        $version: v1
        $permissions: /bali/permissions/public/v1
    )
    $account: #D33SKKF2FV9BCWF6Z50CJ44A6W2FRW2P
    $protocol: v1
    $certificate: [
        $tag: #K188WR9SJJTYVWSDHBYSNM49CFX7MR15
        $version: v1
        $protocol: v1
        $digest: '>
            1V4WXUtWRb2QNx7HiPUxfUIn0s4TIl5VOiKH/V8vFBxA2yEHZJNxcuReWGtP
            WfbUm6ijoshY5mAGBLGf4wgpeQ
        <'
    ]($type: /bali/types/documents/Citation/v1)
    $signature: '>
        qvCmh+OeKKb6DOOU18PlNMNk5DidT01xcUPd9LTRyKGY06k0mSsRgA9lvGn/
        Y25b8nAt/sFfen8UeBziue0qCQ
    <'
]($type: /bali/types/documents/Contract/v1)
```

### In Summary
The [Go Component Framework](https://github.com/bali-nebula/go-component-framework/wiki/Home)
allows us to define components that can capture an endless range of information
and processes. These components can then be digitally notarized (signed) using
the [Go Digital Notary](Home) to certify who created the component, and ensure
that the component cannot be modified—accidentally or otherwise—without the
changes being detected.

To dive in deeper on the parts of the project that interest you most, click on
links listed in the side bar in the upper right corner [↗️](Home) of this page.
