# Use Cases

## Imaging
I have a quick-and-dirty visibility simulator hacked together in my own code, but I know CASA has some nice stuff for this, i.e. supply some baselines and primary beam, get out full XX/XY/YY. Maybe this doesn’t belong in “imaging” though.

## Photometry
Using an image to locate most of the bright radio sources and the target of interest, the software should be able to simultaneously fit all of the designated sources and create light curves of all those sources.
Spectroscopy

## Polarimetry
I have some ambition to eventually port and then improve the [ALBUS](https://www.aips.nrao.edu/cgi-bin/ZXHLP2.PL?ALBUS) ionosphere code, which determines the ionosphere total electron content (TEC) over some point on Earth. This matters more for low-frequency observations. The dispersive delay and Faraday rotation are also useful for calibration.

## Calibration
