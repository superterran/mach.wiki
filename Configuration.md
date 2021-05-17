Mach supports both environment variables and yaml files, by default it expects a .mach.yaml file in your working directory. 

When building projects around mach, always create and commit a base .mach.yaml. Take care not to track variables like docker credentials. 

# Dealing with Secrets

`direnv` can be used to manage configurations that should not be tracked in the repo, such as credentials like `MACH_DOCKER_USER` and `MACH_DOCKER_PASS`. Any configuration from a .mach.yaml file can also be expressed as an environment variable, in all caps, with a MACH_ prefix. i.e. `docker_user` in yaml would be expressed as `$MACH_DOCKER_USER` and can be provided through a pipeline, or something like `direnv`.

Be sure to install direnv first and [configure it](https://direnv.net/docs/hook.html).

~/path/to/mach/project/.envrc
```
export MACH_DOCKER_USER=<docker_username>
export MACH_DOCKER_PASS=<docker_password>
```

Remember to ignore and not track `.envrc`!