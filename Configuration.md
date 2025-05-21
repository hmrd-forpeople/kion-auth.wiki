kion-auth can be configured either via the command line or from a ini file. An example configuration file (with comments) lives in this directory as example.ini. The default location that this will look for the configuration is `${HOME}/.config/kion-auth.ini`

Command-line arguments take precedence over configuration in the ini file.

```
Usage: kion-auth.py [OPTIONS]

Options:
  --credentials TEXT  Location of AWS Credentials file  [default: /home/user/.aws/credentials]
  --config TEXT       Path of configuration file  [default: /home/user/.config/kion-auth.ini]
  --user TEXT         Username used for logging in to kion
  --password TEXT     Password used for logging in to kion
  --profile TEXT      Name of AWS profile to update
  --log TEXT          Path of log file  [default: /home/user/.log/kion-auth.log]
  --debug             Print extra logging
  --help              Show this message and exit.
  ```