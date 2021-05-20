This allows you to store the docker-machine certs bundle in an S3 bucket, paired with restore command, this will let you transfer docker-machines to and from systems using the AWS API. Will require programmatic credentials with permissions to download from S

Usage:
  mach backup <docker-machine> [flags]

Flags:
  -c, --create         create the bucket before attempting backup
  -h, --help           help for backup
  -k, --keep-tarball   keeps the tarball in working directory after upload

Global Flags:
      --config string   config file (default is loaded from working dir, or $HOME/.mach.yaml)