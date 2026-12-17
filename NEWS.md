# NEWS for swephR

## swephR (unreleased)

* New upstream version v2.10.04. This is a major change, since the used ephemeris is switched to DE441. This is also going to be the last release of version 2 of the Swiss Ephemeris.
* Added file swe_deltat.txt

## swephR (0.3.2)

* Add files seorbel.txt (fictitious bodies) and seleapsec.txt (leap seconds)
* Update sefstars.txt (fixed stars)
* Make sure that unused code does not linger after compilation, triggering a warning on CRAN

## swephR 0.3.1

* new upstream version v2.10.03

## swephR 0.3.0

* support all functions from SE's C API
* check for UBSAN errors using https://hub.docker.com/r/rstub/swephr-debug

## swephR 0.2.1

* fix stack overflow write in libswe

## swephR 0.2.0

* new upstream version v2.08
* support for more functions from SE's C API

## swephR 0.1.5

* Fixed compilation problems on Solaris for real

## swephR 0.1.4

* removed compilation warnings and errors on Solaris
* fixed a buffer underflow error

## swephR 0.1.3

* Initial CRAN release
