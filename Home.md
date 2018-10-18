Welcome to the MappingLocations wiki!

## Description:
MappingLocations has been written in Python 3+
It was created using Termux on a Chromebook. Using Jupyter Notebook to provide inline documentation.
### Purpose:
The code has been written to produce a map highlighting specific locations. When looking at a business it is useful to understand where they are based; the size of each location and any other associated businesses. 
Using Bing Maps to both identify the locations (where partial address information is provided) and also to create the detailed map. Python code matplotlib is used to overlay coloured circles at the location. The size and colour of the circles based on the size of the site and the ownership. These are controllable through variables during the initialisation of the code.

The source file is a CSV. The resultant image will be stored in the same directory as the CSV. In addition the code produces an output CSV file (suffix of -out) with all the found data. This allows for validation that the correct locations were found by Bing Maps.

## Installation:
Python needs to have the following modules available:
* requests
* sys
* urllib
* json
* pandas
* PIL
* matplotlib



## Usage:
1. Install the Jupyter Notebook within your development environment. 
1. Configure the "Initialisation Section" as per below
1. Point code at CSV file - as per below
1. Ensure you have an account with Bing Maps - {add link}

### Configuration of Code:

### CSV file