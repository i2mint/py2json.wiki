# cattrs

Found [this article](https://threeofwands.com/why-i-use-attrs-instead-of-pydantic/) that compares attrs to pydantic. 

I think it's relevant in itself to the many of our designs, but the main reason I mention this is because it's where I found [cattrs](https://cattrs.readthedocs.io/en/latest/). 

It brings forth a new term that I might start using: _structuring/unstructuring_ -- I like it because saying _serializing/unserializing_ always bothered me since it can be confused with persistence and carries the "serial" legacy of mapping to bytes. 

[Here](https://cattrs.readthedocs.io/en/latest/readme.html), `cattrs` states clearly that:

_cattrs is an open source Python library for structuring and unstructuring data. cattrs works best with attrs classes, dataclasses and the usual Python collections, but other kinds of classes are supported by manually registering converters._

This separation of the structuring concern is something that bothered me in many of the would-have-helped packages I peeped into to help with the `py2json` problem (and really `py2dataobjicanstoreorsend` in general).





