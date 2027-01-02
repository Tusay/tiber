# TIBER: Target Image Browser for Exposures from Roman

https://tusay.github.io/tiber/

A web viewer for public Nancy Grace Roman Space Telescope Wide Field Instrument images of any target:
detector images (level 2), mosaics (level 3) and color images built from mosaics in several filters.

This repository holds the page (`index.html`) and an index of every public Roman image (`tiles/`, `tiles_l3/`,
`exposures/`, gzip-compressed). The pixels are read in the browser straight from STScI's public storage of Roman data;
nothing else is stored here. The index is rebuilt and uploaded once a day.
