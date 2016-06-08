gm_geoip wiki
=====
Welcome to the gm_geoip wiki. Here you will find documentation for this module. For installation instructions and the like, see README.md in the repository. For example usage of this module, scroll down.

## geoip library
<a name="geoip.OpenDB" href="#geoip.OpenDB">`geoip.OpenDB(string path)`</a>

Opens an MMDB file and returns a GeoIPDB utilizing it.

## GeoIPDB class
<a name="GeoIPDB.GetIPInfo" href="#GeoIPDB.GetIPInfo">`GeoIPDB:GetIPInfo(string ipAddr)`</a>

Returns a table of GeoIP data for the given IP address.

## Example
First download the GeoLite2 City database and place it in your data folder, then run:
```lua
> require("geoip")
> TestDB = geoip.OpenDB("data/GeoLite2-City.mmdb")
> PrintTable(TestDB:GetIPInfo("8.8.8.8"))
accuracy_radius	=	937
city	=	Mountain View
continent	=	NA
country	=	US
latitude	=	37.386
longitude	=	-122.0838
state	=	CA
time_zone	=	America/Los_Angeles
```