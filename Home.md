Welcome to the csc410 wiki!
# How to use pthread.h with windows VS 15
Step 1) Go to ftp://sourceware.org/pub/pthreads-win32/
scroll to bottom of page and download "pthreads-w32-2-9-1-release.zip"

Step 2) Extract the zip, in the file go to Pre-built.2 grab 5 files:
dll/86/pthreadVC2.dll
include/all 3 header files "pthread.h, sched.h, semaphore.h"
lib/86/pthreadVC2.lib

Step 3) edit the pthread.h file to include the following code:
"#if defined(_MSC_VER) && _MSC_VER >= 1900 && !defined(_CRT_NO_TIME_T)
#define _TIMESPEC_DEFINED
#endif" paste this not including the quotes, on line 208 of the file right after the two typedef UL DWORD_PTR declarations, save the file

Step 4) Navigate to your Visual Studio VC folder: ex: C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC, put the 3 .h files in the include folder, the .lib file in the lib folder, and the .dll in the bin folder

Step 5) Load up Visual Studios 2015, create a new project, under the project tab go to properties, click linker->Input, then on the additional dependencies tab click the arrow and then edit, in the top text box type "pthreadVC2.lib" click ok then ok again on the properties window.

# How to enable openmp with Visual Studios 2017/2015
Step 1) open the project properties pages then go C/C++->Language, click on the Open MP Support and select Yes, then hit Ok/Apply
