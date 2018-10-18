Welcome to the MappingLocations wiki!

## Description:
MappingLocations has been written in Python 3+
It was created using Termux on a Chromebook. Using Jupyter Notebook to provide inline documentation.
### Purpose:
The code has been written to produce a map highlighting specific locations. When looking at a business it is useful to understand where they are based; the size of each location and any other associated businesses. 
Using Bing Maps to both identify the locations (where partial address information is provided) and also to create the detailed map. Python code *matplotlib* is used to overlay coloured circles at the location. The size and colour of the circles based on the size of the site and the ownership. These are controllable through variables during the initialisation of the code.

The source file is a CSV. The resultant image will be stored in the same directory as the CSV. In addition the code produces an output CSV file (suffix of -out) with all the found data. This allows for validation that the correct locations were found by Bing Maps.
The coloured circles added to the augmented map will have a transparency level set, this will be different for each circle to handle overlapping circles and show some differentiation. There are 10 transparency levels used and for list of >10 the code repeats the transparency level.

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
1. Install the Jupyter Notebook within your development environment. (e.g. https://mybinder.org/ )
1. Configure the "Initialisation Section" as per below
1. Point code at CSV file - as per below
1. Ensure you have an account with Bing Maps - https://www.bingmapsportal.com/#

### Configuration of Code:
In the initial section of the code are all the variables that you need to update to configure the application for the use case. Those with **REQUIRED** next to them need to be changed to work.
* BingMaps_SubKey = 'xyz' - **REQUIRED** - Enter your BingMaps subkey
* BingMaps_format = 'JPEG' - Output Map format; options: JPEG; PNG or GIF
* BingMaps_Size = '1200,1200' - Output Map size - x,y or horizontal vs vertical
* BingMaps_Style = 'Aerial' - Output Map Style. Options include Aerial; AerialWithLabels; Road; see https://msdn.microsoft.com/en-us/library/ff701716.aspx for more details
* MaxCircle_Size = 30 - The largest circle based on a 600*600 size map. The code will scale accordingly. You can increase the size if required.
* MinCircle_Size = 5 - The minimum circle size based on a 600*600 size map. The code will scale accordingly and this is the smallest circle that will appear on the map, whatever the size of the location/site.
* Output_Map = "XYZ-Locations.jpg" - **REQUIRED** - the name of the Output Map created by Bing Maps.
* Read_CSV = "XYZ-Location" - **REQUIRED** - The input CSV file name (without the CSV) 
* Output_CSV = Read_CSV + "-out" - The CSV output name - this is the resultant CSV following the code running.
* Aug_Map = "Aug-"+ Output_Map - The output Map with the Augmented circles added name.

* Icon_DF = pd.DataFrame(data={'Company':["CompanyA", "CompanyB", "CompanyC"], 'Large':[67,67,67], 'Medium':[67,67,67], 'Small':[67,67,67], 'Colour':['b','r','w']}) - **REQUIRED** A DataFrame that allows you to change the Pushpin Icons. These won't be seen in the augmented map, but will be seen in the Bing Map produced maps. You need to update the Companies with the Company names in the input CSV, these need to be syntaxically the same. You can have more or less than 3 Companies, just amend accordingly. Colour is used for the augmented circles. Icon Codes - 67 is smallest. Colours - (g)reen; (r)ed; (b)lue; (w)hite; (y)ellow

### CSV file
**REQUIRED** in bold.
**Reference** ,  **Site** **Name** ,  Address ,  City ,  Postcode ,  **Users** , Company ,  Longitude  ,  Latitude  
**NOTE** Either Address and City or Postcode are **REQUIRED**

## Output files
### CSV Output
Reference ,  Site Name ,  Address ,  City ,  Postcode ,  Users , Company ,  Longitude  ,  Latitude  , Icon  ,  Icon_Coord_x  , Icon_Coord_y  
The final 3 fields cover items required as part of the running of the code. Icon stores the Icon assigned to the site and the Circle Colour. Icon_Coord_x and _y are the locations on the map of where the pushpins are located and the centre of the circle.
You should use the CSV Output file to identify issues with the map before re-running.


