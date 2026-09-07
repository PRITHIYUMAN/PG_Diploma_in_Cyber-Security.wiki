# OpenStego 

OpenStego — open-source steganography tool (Java-based). Two main functions: data hiding and watermarking.

## LSB Steganography — How It Works

Every pixel in an image is made of color channels (RGB), each stored as 8 bits (0-255). The least significant bit — the last bit — barely affects the visible color. Change it, and the pixel value shifts by at most 1 (e.g., 254→255). Invisible to the human eye.

## Embedding process:

1. Convert secret message to binary
1. Walk through pixel bytes (R, G, B channels) in sequence
1. Replace the LSB of each byte with one bit of your message
1. Repeat until message is fully embedded (plus often a length header or terminator sequence)

## Detection Techniques

1. Visual/statistical — Chi-square attack
LSBs of natural, unmodified images are essentially random noise but follow certain statistical distributions. Uniform LSB embedding flattens this distribution unnaturally. Chi-square test compares expected vs observed pair-of-values frequencies — flags images with high confidence.

2. RS (Regular-Singular) Analysis
More robust — analyzes how pixel groups behave when you flip LSBs, measuring "smoothness" changes. Can estimate the percentage of image that's been altered, not just yes/no.

3. Visual attacks — LSB plane extraction
Simplest: extract and display just the LSB plane as its own image.
zsteg -a image.png          # automated LSB extraction/analysis
stegsolve.jar                # GUI tool, cycles through bit planes visually

Hidden data often shows up as visible patterns/noise in the LSB plane when overlaid, especially if the payload wasn't encrypted first (structured data ≠ random noise).

4. File signature / entropy tools
binwalk image.png            # embedded file signatures
exiftool image.png           # metadata anomalies
stegdetect image.png         # purpose-built stego detector (JPEG-focused)

5. Histogram analysis
Plot pixel value frequency. LSB embedding creates "pairs of values" (PoV) artifacts — values like 2k and 2k+1 become equally frequent, unlike natural images where they usually differ. Visible as comb-like pattern in histogram.

Practical order for CTF/forensics:

file → strings → exiftool → binwalk → zsteg -a → stegsolve (bit planes) → chi-square (stegexpose)

Example:
<img width="697" height="421" alt="Screenshot 2026-09-07 194004" src="https://github.com/user-attachments/assets/2301c403-7b72-493e-b870-49737fdbda5b" />

