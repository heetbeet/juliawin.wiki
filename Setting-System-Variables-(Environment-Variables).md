This page describes how to set a _System Variable_ / _Environment Variable_ in JuliaWin.


## JuliaWin Base

The base script (See `activate-juliawin-environment.bat`) defines:

```
juliawin_home = absolute path of base directory
juliawin_bin = %juliawin_home%\bin
juliawin_packages = %juliawin_home%\packages
juliawin_userdata = %juliawin_home%\userdata
juliawin_sh = juliawin_packages%\git\bin\sh.exe or %PROGRAMFILES<(x86)>%\Git\bin\sh.exe or sh.exe from where git
juliawin_activated = 1

JULIA_DEPOT_PATH = %juliawin_userdata%\.julia
CONDA_JL_HOME = %juliawin_packages%\conda
PYTHON = empty by use of %JULIA_DEPOT_PATH%\config\startup.jl, since bat cannot set empty variables
```

The following directories are added to `PATH`:

 * `%juliawin_packages%\julia\bin`.
 * `%juliawin_packages%\curl\bin`.
 * `%juliawin_packages%\vscode`.

## User Controlled System Variables

The user may edit `userdata\startup.cmd` or `userdata\startup.bat` as an auxiliary batch file to set the environment.  
This allows the user to update the path, add more variables or any other things required before launching Julia or other binaries.
For the implementation, see https://github.com/heetbeet/juliawin/issues/64.