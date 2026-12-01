# Section 3: Find a planetary or asteroid name

Find a planetary or asteroid name.

## Usage

``` r
swe_get_planet_name(ipl)
```

## Arguments

- ipl:

  Body/planet as integer (SE\$SUN=0, SE\$Moon=1, ... SE\$PLUTO=9)

## Value

`swe_get_planet_name` returns the object's name as string

## Details

- swe_get_planet_name():

  Convert object number into object name.

## See also

Section 3 in <https://www.astro.com/swisseph/swephprg.htm>. Remember
that array indices start in R at 1, while in C they start at 0!

## Examples

``` r
data(SE)
swe_get_planet_name(SE$MOON)
#> [1] "Moon"
```
