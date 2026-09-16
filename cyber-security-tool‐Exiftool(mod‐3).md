# Exiftool

metadata read/write tool for images, docs, PDFs, and hundreds of other formats.

## Install:

bash
* sudo apt install libimage-exiftool-perl 
* brew install exiftool

## Basic Usage

Read all metadata:
bash
exiftool file.jpg

## Writing/Editing Metadata
Set a tag:

bash
exiftool -Author="Sri" file.jpg

## Remove ALL metadata:

bash
exiftool -all= file.jpg


### Flag | Purpose

* -json | JSON output
* -csv | CSV output
* -s | short tag names
* -G | show tag group (EXIF, IPTC, XMP, etc.)
* -a | allow duplicate tags
* -u | show unknown tags too
* -b | output binary (for extracting embedded thumbnails/files)

### Example
<img width="1877" height="705" alt="image" src="https://github.com/user-attachments/assets/2b044cc3-ea53-430b-a10b-c32a87fdf43a" />




