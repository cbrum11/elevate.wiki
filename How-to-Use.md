# "How to Use" Table of Contents

This guide will show you how to use the Elevate script to create your own custom elevation profiles.

[Step 1 | Map The Route and Export .KML File](https://github.com/cbrum11/elevate/wiki/How-to-Use#step-1--map-the-route-and-export-kml-file)

[Step 2 | Use .KML File to Pull Out Dirty Latitude/Longitude Data](https://github.com/cbrum11/elevate/wiki/How-to-Use#step-2--use-kml-file-to-pull-out-dirty-latitudelongitude-data)

[Step 3 | Use the Elevate Python Script to Create .CSV Elevation File](https://github.com/cbrum11/elevate/wiki/How-to-Use#step-3--use-the-elevate-python-script-to-create-csv-elevation-file)

[Step 4 | Open the .CSV File and Graph That Motha'](https://github.com/cbrum11/elevate/wiki/How-to-Use#step-4--open-the-csv-file-and-graph-that-motha)

[Step 5 | Make Sick Art!](https://github.com/cbrum11/elevate/wiki/How-to-Use#step-5--make-sick-art)

## Step 1 | Map The Route and Export .KML File

The first thing required is to map whatever route you desire.  Navigate to Google's [My Maps](https://www.google.com/maps/about/mymaps/) and begin creating your route.

**Note:**  _If you don't already have a Google account you'll need to create one.  Unfortunately, after you do this, they will own your soul (and your data)._

**1. Click "Create A New Map"**

<p align="">
<img src="https://github.com/cbrum11/elevate/blob/master/IMG/New_Map.png?raw=true" height="">
</p>

**2. Give Your Map a Clever Name**

<p align="">
<img src="https://github.com/cbrum11/elevate/blob/master/IMG/Map_Name.png?raw=true" height="150">
</p>

**3. Click the "Get Directions" Icon**

<p align="">
<img src="https://github.com/cbrum11/elevate/blob/master/IMG/Directions.png?raw=true" height="60">
</p>

**4. Enter Your Starting and Ending Locations**

<p align="">
<img src="https://github.com/cbrum11/elevate/blob/master/IMG/Destinations.png?raw=true" height="150">
</p>

**5. Review Your Route**

<p align="">
<img src="https://github.com/cbrum11/elevate/blob/master/IMG/Result.png?raw=true" height="200">
</p>

**6. Edit Your Route by Clicking and Dragging the Blue Line as Necessary**

<p align="">
<img src="https://github.com/cbrum11/elevate/blob/master/IMG/Edit_Result.png?raw=true" height="400">
</p>

**7. When Satisfied, Click the "Three Dot Symbol" Near the Map Name to Export .KML File**

<p align="">
<img src="https://github.com/cbrum11/elevate/blob/master/IMG/Export_KML.png?raw=true" height="200">
</p>

**8.  Download the .KML File to Your Computer**

## Step 2 | Use .KML File to Pull Out Dirty Latitude/Longitude Data

Now we have the .KML file that contains the latitude and longitude points of the route we created.  Our next step is to convert this file to a use-able format for the Elevate Python script.

**1. Open the .KML file in Google Earth.**

If you do not have Google Earth, you can download it [HERE](https://www.google.com/earth/download/gep/agree.html).  Once it's installed, you should be able to click the .KML file to open it in Google Earth.  Once it is opened, you should see something similar to the following.

<p align="">
<img src="https://github.com/cbrum11/elevate/blob/master/IMG/Right_Click.png?raw=true" height="300">
</p>

**2. Right Click the Blue Route Line, Choose "Copy", and then Paste the Data Into Your Favorite Text Editor.**

Delete everything in the data except the values between the "coordinates" brackets.  You should end up with something similar to the following image.  Make sure the data begins at the very top of the .txt file and no spaces exist.  Finally, save the coordinates .txt file with any name you wish.  Make sure you save it in your main Python directory.

<p align="">
<img src="https://github.com/cbrum11/elevate/blob/master/IMG/Text_File_Edit.png?raw=true" height="">
</p>

## Step 3 | Use the Elevate Python Script to Create .CSV Elevation File 

The Elevate Python script works by completing 3 main tasks:

1. Clean/format the lat/long values
2. Request elevation data from Google Maps API
3. Place all this data in a .csv file

The following Python modules are needed to properly run the Elevate Python script.  If you do not have them, simply enter the following commands in console.

* Requests
`pip install requests`
* Numpy
`pip install numpy`
* Math
`comes with standard Python download`
* CSV
`comes with standard Python download`

To run the Elevate script, you will also need your own Google Maps Elevation API key.  [Follow these instructions](https://developers.google.com/maps/documentation/elevation/start#get-a-key) to get your own API key.

Once you have an API key downloaded, [download the Elevate repository](https://github.com/cbrum11/elevate.git) in whatever manner you choose.  Place both **elevate_execute.py** and **elevate_functions.py** into your primary Python directory. 

<p align="">
<img src="https://github.com/cbrum11/elevate/blob/master/IMG/Main_Directory.png?raw=true" height="100">
</p>

Open **elevate_execute.py** with IDLE (or your primary Python IDE of choice).  Replace the following variables at the top of the file with arguments that match your specific system.

<p align="">
<img src="https://github.com/cbrum11/elevate/blob/master/IMG/Custom_Variables.png?raw=true" height="200">
</p>

Once you finish changing the above 3 variables, save and run the module.  If all went well you should see...

<p align="">
<img src="https://github.com/cbrum11/elevate/blob/master/IMG/Success.PNG?raw=true" height="200">
</p>

**IMPORTANT NOTE:**  _If running the script gives you an error that mentions security certificates, the certifi module bug is likely crushing your dreams.  Simply rollback to an earlier version of certifi with the following console command and re-run the module._

`pip uninstall -y certifi && pip install certifi==2015.04.28`

## Step 4 | Open the .CSV File and Graph That Motha'

Now that the hard part is over it's time to reap the rewards of your work.  Navigate to your main Python directory and you should have a .CSV file named whatever you chose for the csvfile variable.

If you have have excel installed on your computer, you should be able to simply double click the file to open it.  If you use another .CSV reading program, you're on your own.

**Note:**  _I added the "Latitude, Longitude, Distance, and Elevation" labels in excel.  All values are in meters.  If you prefer different units, conversions are easy in Excel.  If you want to code-in different units, by all means, create an issue or make a branch._

<p align="">
<img src="https://github.com/cbrum11/elevate/blob/master/IMG/Data_Columns.png?raw=true" height="300">
</p>

To get an idea of what you're dealing with, graph the elevation on the y-axis and the distance on the x-axis.  Voilà!  Killer custom elevation profile.

<p align="center">
<img src="https://github.com/cbrum11/elevate/blob/master/IMG/Elevation_Profile.png?raw=true" height="300">
</p>


## Step 5 | Make Sick Art!

WORK IN PROGRESS....