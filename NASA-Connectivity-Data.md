The NASA [eyes.nasa.gov](https://eyes.nasa.gov) site provides a wealth of information about the DSN and Mars-surface to Mars-orbit connectivity.

# Mars Surface to Mars Orbit Connectivity
This dataset contains a month's worth (March 2024) of Mars surface to Mars orbit connectivity.
[mars_orbit_contacts.txt](https://github.com/keithlscott/opennetem/files/14863465/mars_orbit_contacts.txt)

Each line of the file is a JSON string describing a single overflight.  All overflights reported by eyes.nasa.gov are listed, including those that were not used (where the elevation angle was too low, e.g.).

# DSN Connectivity
The following file contains json-formatted versions of the XML for most of March, 2024 obtained by scraping eyes.nasa.gov every few seconds.  Each line is a JSON string that describes the DSN state at a single point in time.  In converting from XML to JSON, the relationship between DSN antenna number and location has been lost.  This information is easily knowable, however.

[DSN_2024_03.dat.gz](https://github.com/keithlscott/opennetem/files/14871784/DSN_2024_03.dat.gz)
