

### Ecto Migration
```
mix ecto.gen.migration create_account
mix ecto.gen.migration create_license
mix ecto.gen.migration create_history

$ mix ecto.migrate
```

### Release
tyyu@adapc2 MINGW64 /c/LicenseServer/backsol
$ MIX_ENV=prod mix release

### copy Dist folder
_build/rel/APP/bin/dist

### Run
C:\LicenseServer\backsol\_build\prod\rel\backsol\bin>backsol start

### install
```
C:\LicenseServer\backsol\_build\prod\rel\backsol\bin>backsol install
C:\LicenseServer\backsol\_build\prod\rel\backsol\erts-12.1.5\bin\erlsrv.exe: Service backsol_backsol added to system.
Service installed but not started. From now on, it must be started and stopped by erlsrv:

    C:\LicenseServer\backsol\_build\prod\rel\backsol\erts-12.1.5\bin\erlsrv.exe start backsol_backsol
    C:\LicenseServer\backsol\_build\prod\rel\backsol\erts-12.1.5\bin\erlsrv.exe stop backsol_backsol
    C:\LicenseServer\backsol\_build\prod\rel\backsol\erts-12.1.5\bin\erlsrv.exe remove backsol_backsol
    C:\LicenseServer\backsol\_build\prod\rel\backsol\erts-12.1.5\bin\erlsrv.exe list
    C:\LicenseServer\backsol\_build\prod\rel\backsol\erts-12.1.5\bin\erlsrv.exe help
```


truncate table history restart identity;