Mach supports both environment variables and yaml files, by default it expects a .mach.yaml file in your working directory. 

When building projects around mach, always create and commit a base .mach.yaml. Consider setting environment variables `MACH_DOCKER_USER` and `MACH_DOCKER_PASS` until a better way to provide these secrets are implemented (probably hinting from ~/.docker/config.json`). 
