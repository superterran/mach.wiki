This allows you to restore the docker-machine certs bundle from an S3 bucket, paired with the backup command, this will let you transfer docker-machines to and from systems using the AWS API. Will require programmatic credentials with permissions to download from S3.

Usage:
  mach restore <docker-machine> [flags]

Flags:
  -h, --help           help for restore
  -k, --keep-tarball   keeps the tarball in working directory after upload

Global Flags:
      --config string   config file (default is loaded from working dir, or $HOME/.mach.yaml)