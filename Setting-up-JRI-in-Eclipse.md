* Install R package 'rJava'
* Set the Environmental Variables via Control Panel so PATH contains:
  * R library location\rJava\jri\x64 
  * Program Files\R\R-3.X.X\bin\x64

* In Eclipse download the R Java Eclipse Plugin and copy to Program Files\ ... Eclipse\plugins

* Set Eclipse > Preferences > RJAVA
  * JRI DLL: rlibrray\rJava\jri\x64
  * JRI JARS: rlibrray\rJava\jri
  * R DLL: Program Files\R\R-3.X.X\bin\x64
  * JVM DLL: Program Files\Java\jre7\bin\server

* Ensure that file "x64\jri.dll" is in java.library.path
  * check with: System.getProperty("java.library.path"). Just after user logon the middleware prints the JAVA LIBRARY PATH:

```
JAVA LIBRARY PATH >>>
C:\Program Files\Apache Software Foundation\Tomcat 8.5\bin;C:\Windows\Sun\Java\bin;C:\Windows\system32;C:\Windows;C:\ProgramData\Ora
cle\Java\javapath;C:\Python27\;C:\Python27\Scripts;C:\Program Files (x86)\Intel\iCLS Client\;C:\Program Files\Intel\iCLS Client\;C:\
Windows\system32;C:\Windows;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowerShell\v1.0\;C:\Program Files\Intel\Intel(R) Man
agement Engine Components\DAL;C:\Program Files (x86)\Intel\Intel(R) Management Engine Components\DAL;C:\Program Files\Intel\Intel(R)
 Management Engine Components\IPT;C:\Program Files (x86)\Intel\Intel(R) Management Engine Components\IPT;C:\Program Files\Intel\WiFi
\bin\;C:\Program Files\Common Files\Intel\WirelessCommon\;C:\Users\admin\.dnx\bin;C:\Program Files\Microsoft DNX\Dnvm\;C:\Program Fi
les (x86)\Windows Kits\8.1\Windows Performance Toolkit\;C:\MinGW\msys\1.0\bin;C:\Program Files\PostgreSQL\9.5\bin;C:\Program Files\R
\R-3.2.3\bin\x64;C:\Program Files\Microsoft SQL Server\Client SDK\ODBC\110\Tools\Binn\;C:\Program Files (x86)\Microsoft SQL Server\1
20\Tools\Binn\;C:\Program Files\Microsoft SQL Server\120\Tools\Binn\;C:\Program Files\Microsoft SQL Server\120\DTS\Binn\;C:\Program
Files (x86)\Microsoft SQL Server\120\Tools\Binn\ManagementStudio\;C:\Program Files (x86)\Microsoft SQL Server\120\DTS\Binn\;C:\Progr
am Files\nodejs\;C:\Program Files\Apache Software Foundation\apache-maven-3.3.9\bin;C:\Program Files\R\R-3.4.0\bin;C:\Program Files
(x86)\Skype\Phone\;.
```

* For R, .libPaths() must be set as R_LIBS_USER Envioronment Variable
* When installing R packages for use with JRI, run R in Admin mode




