# Required setup for running under le-das
## Cygwin
* Create /var/run/linkeng
* Make sure your have flight defined in both /etc/passwd and /etc/group

## Linux
* Create flight user and flight group
* Create /var/run/linkeng
  * In most cases, this must be recreated after every reboot
  * chown flight:flight /var/run/linkeng
  * chmod g+ws /var/run/linkeng
* Make sure users are added to the flight group
