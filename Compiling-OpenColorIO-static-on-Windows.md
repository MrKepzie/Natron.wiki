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
Also, still in OpenColorABI.h, make the following changes:

    #elif defined(_WIN32) || defined(_WIN64) || defined(_WINDOWS) || defined(_MSC_VER)
        // Windows requires you to export from the main library and then import in any others
    #ifndef OpenColorIO_STATIC
        #if defined OpenColorIO_EXPORTS
          #define OCIOEXPORT __declspec(dllexport)
        #else
	      #define OCIOEXPORT __declspec(dllimport)
        #endif
    #else
	    #define OCIOEXPORT
    #endif
        #define OCIOHIDDEN
    #else // Others platforms not supported atm
        #define OCIOEXPORT
        #define OCIOHIDDEN
    #endif

Save & close.
Open OpenColorIO.sln under OpenColorIO\build\
Now, in the properties of the OpenColorIO_STATIC project (right click on the project in the project tree), go to 
Configuration Properties --> C/C++ ---> Preprocessor and add OpenColorIO_STATIC to the Preprocessor Definitions. Also remove OpenColorIO_EXPORTS from these defintions.

Go to Configuration Properties->C/C++->General
Edit Additional Include Directories and add a new line where the boost root directory is located, e.g:
C:\local\boost_1_55

Go to Go to Configuration Properties->C/C++-> Code generation and set Runtime library to Multi-threaded (/MT).

Click OK and close.

Select the build scheme to Release or Debug (depending on what version you want to build).
Right click on the OpenColorIO_STATIC project and click on build.
That's it, you should now have the OpenColorIO.lib under
OpenColorIO\build\src\core\Release

Note that if you see linking errors about conflicting machine types (x86 and x64) make sure the option
Configuration Properties--> Linker ---> Advanced --> Target Machine is set to x64 if you're doing a 64 bits build , x86 otherwise.

NB: if you have troubles with tinyxml and yamlcpp, I suggest you to compile them yourself with the sln file (you can generate them yourself from the cmake config in the respective folder).