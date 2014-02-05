Compiling OpenColorIO
---------------------

### Pre-req

* Visual studio 2008/2010/2012 installed. Other versions have not been tested.

* [git](http://git-scm.com/downloads).

* [cmake](http://www.cmake.org/cmake/resources/software.html)

* [patch](http://sourceforge.net/projects/gnuwin32/files/patch/2.5.9-7/patch-2.5.9-7-bin.zip/download?use_mirror=freefr&download=)

* [dos2unix](http://sourceforge.net/projects/dos2unix/)

* [boost](http://www.boost.org/users/download/)

All these tools should be in your Path environment variable so you can use them from the command line. To edit the path environment variable you need to go to:
Start->Controls panel->System and security->System->Advanced System Settings (on the left dock)--> go to the "Advanced" tab --> click "Environment Variables"--> in the "System variables" table, locate the "Path" variable and click edit. At the end of
the line, add ";your\path\you\want\to\add\bin" (without quotes)
Once you changed an environment variable, you need to restart the command line tool in order to have the new variable taken into account.

#Clone the rep:

Open the Visual Studio Command Prompt of the version of visual studio you plan on using.
Go to the directory where you want to clone OpenColorIO and type:

	git clone https://github.com/imageworks/OpenColorIO
	cd OpenColorIO
	
Create a directory named "build" within OpenColorIO\
type:
	cd build
	cmake ..
This should create a OpenColorIO.sln. If not this is probably because of conflicting versions of visual studio co-existing.

#Convert patch files to dos format
In your command line type :
	cd ..
	cd ext
(you should now be in OpenColorIO\ext\)
	dos2unix.exe yaml-cpp-0.3.0.patch
	dos2unix.exe yaml-cpp-0.5.1.patch
	dos2unix.exe tinyxml_2_6_1.patch

#Compiling OpenColorIO.sln.

Open OpenColorIO\build\export\OpenColorABI.h and edit the line

        #define OCIO_USE_BOOST_PTR 0

So it becomes

	#define OCIO_USE_BOOST_PTR 1

Save & close.

Open OpenColorIO.sln under OpenColorIO\build\
Right click on the OpenColorIO_STATIC project --> Properties.
Go to Configuration Properties->C/C++->General
Edit Additional Include Directories and add a new line where the boost root directory is located, e.g:
C:\local\boost_1_55
Click OK and close.

Select the build scheme to Release or Debug (depending on what version you want to build).
Right click on the OpenColorIO_STATIC project and click on build.
That's it, you should now have the OpenColorIO.lib under
OpenColorIO\build\src\core\Release
