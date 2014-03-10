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

We only provide a zip package for windows. Unzip and double-click on Natron.exe to start the program.
Currently we only compiled the app in 32 bits, meaning the memory consumption is limited to 4GB of RAM. We're looking for people willing to build Natron for windows in 64 bits. We're also looking for people willing to create an installer for the end-user, if possible using http://qt-project.org/wiki/Qt-Installer-Framework.

[Sourceforge download](https://sourceforge.net/projects/natron/files/)


Installing on Linux platforms<a id = "Linux"></a>
------------------------------

Currently we do not provide binaries for linux distributions. Natron is really easy to compile. Just follow the [instructions](https://github.com/MrKepzie/Natron/blob/master/INSTALL_LINUX.txt).
In order to read and write images you need to compile the openfx-io plug-ins which can be found [here](https://github.com/MrKepzie/openfx-io). Follow the instructions in the README of that repository. 

Same thing applies for all open-source OpenFX plug-ins. Just compile them from their respective repositories.

We're looking for people willing to create packages of Natron and some basic open-source OpenFX plug-ins on any Linux distribution. Please contact-us on [Natron's forum](https://groups.google.com/forum/?hl=en#!forum/natron-vfx) if you plan on doing so.