We had initially been looking at using the RaspberryPi as a compute / camera platform because of its low cost, but they have become extremely hard to come by since the pandemic.

The current plan is to use Sharpcap on MicrosoftWindows and PlanetarySystemStacker.

## Data Pipeline

For sharing data, FITS is the standard Astronomy format. Our archival format should use that, and we should concentrate on capturing appropriate metadata within it (??). 

We should probably work on ways to make kstars more approachable, as it is feature-rich.
It already provides a mechanism for taking photos in FITS format, allows scripting, and controls equipment using INDI.

However, people doing prototyping may need to do things themselves.  A COTS digital camera will have a variety of potential raw formats.  For example, `raspistill --raw` embeds the raw data into the JPEG file as additional metadata.  Canon cameras have their CR3 format.   The program ASTAP is bundled with astroberry and uses libraw to read raw formats but doesn't know about the Raspberry Pi format [check this] and can be used to convert to FITS.

## Control software


