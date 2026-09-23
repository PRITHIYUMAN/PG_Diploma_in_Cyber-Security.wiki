# zsteg
zsteg is a Ruby tool for detecting steganography in PNG/BMP files (mainly LSB steganography). Common in CTFs.

gem install zsteg

sudo apt install zsteg

## Basic usage:

* zsteg image.png   | scan with all default methods
* zsteg -a image.png  | try ALL methods (slow but thorough)
* zsteg -E "b1,rgb,lsb,xy" image.png   | extract specific payload once you spot it
* zsteg -v image.png   | verbose, more channel/bit combos

## Common workflow:

zsteg image.png | less | eyeball output for interesting strings/files
zsteg image.png -a > full.txt | dump everything, grep later

### What it's checking:
 bit-planes (LSB/MSB) across R/G/B/A channels, in different orders (xy, yx), looking for embedded strings, files (zlib, PNG headers, zip signatures), or patterns. Output lines like b1,r,lsb,xy => "some text" mean: bit 1, red channel, least significant bit, scanned left-to-right/top-to-bottom.

