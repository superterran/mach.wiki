Mach supports both environment variables and yaml files, by default it expects a .mach.yaml file in your working directory. 

When building projects around mach, always create and commit a base .mach.yaml. Take care not to track variables like docker credentials. `direnv` can be used to track `MACH_DOCKER_USER` and `MACH_DOCKER_PASS`.

Be sure to install direnv first and [configure it](https://direnv.net/docs/hook.html).

~/path/to/mach/project/.envrc
```
export MACH_DOCKER_USER=<docker_username>
export MACH_DOCKER_PASS=<docker_password>
```