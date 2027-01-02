# GPA Calculator

A small desktop GPA calculator built with Python and Tkinter. Enter course
names, choose grades and credits, and calculate a credit-weighted semester GPA.

## Features

- Starts with five course rows and lets you add rows up to a maximum of seven
- Supports grades from A+ through F, including plus/minus grades
- Supports course credits from 0.5 to 4.0 in half-credit increments
- Skips incomplete rows and displays the calculated GPA to two decimal places
- Includes the UI images used by the desktop interface

The grade-point scale is defined in `Main.py`; check your institution's grading
policy before using the result.

## Tech stack

- Python 3
- Tkinter for the desktop interface
- PNG assets in `assets/frame0/`

## Run locally

Install Python 3 with Tkinter available, then run the command from the project
root so the relative asset paths resolve:

```sh
python Main.py
```

On Linux distributions that package Tkinter separately, install the matching
system package (for example, `python3-tk` on Debian/Ubuntu). The source file is
named `Main.py` with a capital `M`.
