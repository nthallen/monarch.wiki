# Appgen best practices
## Driver distribution

The standard directory layout for an experiment looks like:
* src
  * TM
    * MyExp.spec
    * ...
  * MyDriver
    * MyDriver.cc
    * TM
      * MyDriver.agm
      * ...

The standard method for building the instrument software is to run

`$ make distribution`

in `src/TM`. We would like to make sure that when we do that we
will be assured of getting the latest updates from MyDriver and
the MyDriver Module. For the most part, appgen takes care of that.
It knows that it must regenerate source files if the templates
have been changed. It does not directly address making sure the
driver itself is up to date.
