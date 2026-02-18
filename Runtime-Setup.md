# Required setup for running under Monarch
## Cygwin
* Create /var/run/monarch

## Linux
The Linux setup is now handled by the script `/usr/local/share/monarch/setup/monarch_setup.sh`. It covers the following:

* Create flight user and flight group
* Create /var/run/monarch
  * chown flight:flight /var/run/monarch
  * chmod g+ws /var/run/monarch
* Make sure users are added to the flight group
