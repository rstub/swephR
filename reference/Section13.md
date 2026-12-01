# Section 13: House cusp, ascendant and Medium Coeli calculations

Calculate house cusp, ascendant, Medium Coeli, etc. calculations

## Usage

``` r
swe_houses_ex(jd_ut, cuspflag, geolat, geolon, hsys)

swe_houses_armc(armc, geolat, eps, hsys)

swe_house_name(hsys)
```

## Arguments

- jd_ut:

  UT Julian day number as double (day)

- cuspflag:

  cusp flag as integer (0 \[tropical\], SE\$FLG_SIDEREAL,
  SE\$FLG_RADIANS)

- geolat:

  geographic latitude as double (deg)

- geolon:

  geographic longitude as double (deg)

- hsys:

  house method, one-letter case sensitive as char

- armc:

  right ascension of the MC as double (deg)

- eps:

  ecliptic obliquity as double (deg)

## Value

`swe_houses_ex` returns a list with named entries: `return` status flag
as integer, `cusps` cusps values as double and `ascmc` ascendent, MCs.
etc. as double.

`swe_houses_armc` returns a list with named entries: `return` status
flag as integer, `cusps` cusps values as double and `ascmc` ascendent,
MCs, etc. as double.

`swe_house_name` returns the house name as string

## Details

- swe_houses_ex():

  Calculate houses' cusps, ascendant, Medium Coeli (MC), etc.

&nbsp;

- swe_houses_armc():

  Calculate houses' information from the right ascension of the Medium
  Coeli (MC).

&nbsp;

- swe_houses_name():

  Provide the house name.

## See also

Section 13 in <https://www.astro.com/swisseph/swephprg.htm>. Remember
that array indices start in R at 1, while in C they start at 0!

## Examples

``` r
swe_houses_ex(1234567, 0, 53, 0, 'B')
#> $return
#> [1] 0
#> 
#> $cusps
#>  [1]   0.000000  46.391363  67.696226  88.035097 108.281672 145.505020
#>  [7] 186.384678 226.391363 247.696226 268.035097 288.281672 325.505020
#> [13]   6.384678   0.000000   0.000000   0.000000   0.000000   0.000000
#> [19]   0.000000   0.000000   0.000000   0.000000   0.000000   0.000000
#> [25]   0.000000   0.000000   0.000000   0.000000   0.000000   0.000000
#> [31]   0.000000   0.000000   0.000000   0.000000   0.000000   0.000000
#> [37]   0.000000
#> 
#> $ascmc
#>  [1]  46.39136 288.28167 289.86020 196.25846  21.55082  13.66992  31.44835
#>  [8] 193.66992   0.00000   0.00000
#> 
swe_houses_armc(12, 53, 23, 'B')
#> $return
#> [1] 0
#> 
#> $cusps
#>  [1]   0.00000 125.97068 147.38669 169.96807 193.00244 233.05493 269.54195
#>  [8] 305.97068 327.38669 349.96807  13.00244  53.05493  89.54195   0.00000
#> [15]   0.00000   0.00000   0.00000   0.00000   0.00000   0.00000   0.00000
#> [22]   0.00000   0.00000   0.00000   0.00000   0.00000   0.00000   0.00000
#> [29]   0.00000   0.00000   0.00000   0.00000   0.00000   0.00000   0.00000
#> [36]   0.00000   0.00000
#> 
#> $ascmc
#>  [1] 125.97068  13.00244  12.00000 263.98576 101.07060  71.50788 116.41241
#>  [8] 251.50788   0.00000   0.00000
#> 
swe_house_name('G')
#> [1] "Gauquelin sectors"
```
