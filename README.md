Note: For education purpose only.
# js-stager-generator
A Python script to generate a sample JS stager payload.

## Usage
```
usage: main.py [-h] -c COMMAND -o OUTFILE

options:
  -h, --help            show this help message and exit
  -c COMMAND, --command COMMAND
                        Specify Windows command to be executed.
  -o OUTFILE, --outfile OUTFILE
                        Specify output filename
```
## Example
```
python3 main.py -c calc.exe -o test.js
```