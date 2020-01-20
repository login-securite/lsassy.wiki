Welcome to the lsassy wiki!

You'll find details about lsassy standalone tool, how to use in in python code and CrackMapExec module.

Basically, lsassy tries to dump lsass on the remote host, then parses lsass dump **remotely** to extract credentials.

Three different methods are implemented to dump lsass

1. Using `comsvcs.dll` DLL with `rundll32.exe` executable. This method only uses built-in Windows tools
2. Using `procdump.exe`. For this method to work, procdump.exe will be uploaded from attacker host to target host and executed remotely
3. Using `dumpert.exe`. For this method to work, dumpert.exe will be uploaded from attacker host to target host and executed remotely

If you want to have more details, you can read the associated blog post:

[Remotely extract credentials from lsass](https://en.hackndo.com/remote-lsass-dump-passwords/)

Have fun!