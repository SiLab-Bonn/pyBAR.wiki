h1. Windows Compiler

* Under windows, be sure you have Visual Studio 2008. VS 2013 wouldn’t work, since distutils does not support it so far. Best way is to have the Professional Version of VS. If this is not available install the Express Version.

* If you want to have a 64-bit compiler in the Visual Studio Express Version follow this hack:
** Since VS2008, doesn’t come with a 64-bit compiler, after Installing VS 2008, install Windows SDK for Windows7 and .NET Frame Work Sp1 ("link":http://www.microsoft.com/en-us/download/details.aspx?id=3138)
** During installation, only tick Windows Headers and Libraries and Visual C++ Compilers
!{width: 40%}VCinstall.PNG!
** To verify that you have all installed components, check that the Microsoft SDK contains the "amd64" version of the C/C++ compiler "cl.exe". This is usually installed into _C:\Program Files (x86)\Microsoft Visual Studio 9.0\VC\bin\amd64\cl.exe_
** copy _.../VC/bin/vcvars64.bat_ to _.../VC/bin/vcvarsamd64.bat_
copy _.../VC/bin/vcvars64.bat_ to _.../VC/bin/amd64/vcvarsamd64.bat