Builds docker images and pushes them to a registry. Useful for maintaining multiple docker images for customizing infrastructure. Each image should get it's own directory in the images directory, by default the `./images` directory in your current working dir. If `mach build` is ran with no arguments, it will try to build every image discovered.

* `images/<image_name>/Dockerfile` is the default image to be built, this is a proper Dockerfile and should not use the templating system.
* `images/<image_name>/Dockerfile-<variant>` The variant can be used to build alternate images, when pushed to the registry the variant is appended to the image name.
* `images/<image_name>/Dockerfile[-<variant>].tpl` using the `.tpl` will process through the templating engine. This allows for including partial templates.

## Templating

* [golang templating package](https://gowebexamples.com/templates/)

Template includes are supported, they can use used by including `images/<image_name>/includes/<template.tpl>` and referencing them in your Dockerfile.tpl's with `{{ template "template.tpl"}}`

Read the documentation above for more info on usage of templates, including how to do conditionals and loops. 

## Building with Git Branches

This command will also take into account which branch you were on in the working directory when building images. If it's in a branch other than `main`, it will additionally append the branch name to the build tag. In this way, you can provide a release structure for your images and can optionally test and verify new images for merging them into `main`. 
 
## Configuration

```yaml
---
buildImageDirname: ./path/to/image/dir # image directory relative to the working dir, default is `images/`
defaultGitBranch: main # the mainline git branch
```
requires docker credentials for pushing, refer to the configuration page in this wiki for more details

