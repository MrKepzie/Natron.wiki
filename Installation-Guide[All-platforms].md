This page will guide you through the installation of Natron on all platforms:

[MacOSX](#MacOSX)

[Windows](#Windows)

[Linux](#Linux)

Introduction
------------------------------

Natron is a lightweight compositing software: it doesn't ship with much visual effects plug-ins  as a starter. We chose rather to publish them in separate package, as the end-user might want to install specific suites.
Natron is 100% compatible with [OpenFX](http://openeffects.org/), that means you can install any OpenFX plug-in out there and you'll be able to use it as you're used to in Natron. Isn't it great ? Doing the same things you're used to, but for free.
In this page we will also explain how to install the "base" plug-ins that are essentials for the application to be usable (Image reading/writing plug-ins, etc...). Probably in the future we will have an install process that will allow us to publish Natron with some plug-ins already bundled, but this is kinda tricky to do, and very much time consuming, so we will stick to a "how to" for now.
Nevertheless you can still find open-source or commercial OpenFX plug-ins, here are some great ones:

- ### Open-source:
 * [TuttleOFX](https://sites.google.com/site/tuttleofx/)
 * [OpenFX-IO](https://github.com/MrKepzie/openfx-io) to read anything else
   than standard 8-bits images
 * [OpenFX-Misc](https://github.com/devernay/openfx-misc)
 * [OpenFX-Yadif deinterlacer](https://github.com/devernay/openfx-yadif)
 * [OpenFX-Vegas SDK samples](https://github.com/devernay/openfx-vegas)
 * [OpenFX samples](https://github.com/devernay/openfx) (in the Support and Examples directories)

- ### Commercial:
 * [Furnace by The Foundry](http://www.thefoundry.co.uk/products/furnace/)
 * [KeyLight by The Foundry](http://www.thefoundry.co.uk/products/plugins/keylight/)
 * [GenArts Sapphire](http://www.genarts.com/software/sapphire/overview)
 * [Other GenArts products](http://www.genarts.com/software/other-vfx-products)
 * And probably many more. Please tell us if you successfully tested other commercial plugins.

Installing on MacOSX<a id = "MacOSX"></a>
------------------------------

We provide Natron binaries for MacOSX 10.6 (Snow Leopard) or greater, 32 and 64 bits. 
We also provide binaries for the basic OpenFX plug-ins which are embedded into Natron.

[Sourceforge download](https://sourceforge.net/projects/natron/files/)

Installing on Windows<a id = "Windows"></a>
------------------------------

As of Natron 0.94 we now provide an installer to download for 32 bit and 64 bit versions.

[Sourceforge download](https://sourceforge.net/projects/natron/files/)


Installing on Linux platforms<a id = "Linux"></a>
------------------------------

As of Natron 0.94, we provide Natron binaries for the following linux distributions:

CentOS/RHEL 6.x/7.x (yum install libGLU)
Fedora 20 (yum install libGLU)
Ubuntu 12.04/14.04
Debian 7.5 (apt-get install libegl1-mesa)
openSUSE 13.1
Mageia 4.1
Slackware 14.1

[Sourceforge download](https://sourceforge.net/projects/natron/files/)
