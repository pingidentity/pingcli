### BREAKING CHANGES

- PingOne Verify: Removed the deprecated voice verification configuration from verify policy templates and documentation, following the PingOne Verify API's removal of voice support

### BUG FIXES

- Fixed a misleading "Authentication is not configured" error when a PINGCLI_* environment variable contains an invalid value; the error now names the variable and describes the problem
- Fixed an issue where any pingcli command, including --version and --help, failed when the configuration file was malformed; simple commands now work regardless of configuration-file validity, and real commands report the file, the cause, and recovery steps
- PingOne: Fixed undefined flag error when using `--license-id` in the `pingone licenses names apply` command

