## Step 1 | Map The Route and Export .KML File

The first thing required is to map whatever route you desire.  

Navigate to Google's [My Maps](https://www.google.com/maps/about/mymaps/) and begin creating your route.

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

Delete everything in the data except the values between the <coordinates> brackets.  You should end up with something similar to the following image.  Make sure the data begins at the very top of the .txt file and no spaces exist.  Finally, save the coordinates .txt file with any name you wish.

<p align="">
<img src="https://github.com/cbrum11/elevate/blob/master/IMG/Text_File_Edit.png?raw=true" height="">
</p>

## Step 3 | Use the Elevate Python Script to Create .CSV Elevation File 

1. clean/format the lat/long values, 
2. request elevation data from Google Maps API, 
3. Place all this data in a .csv file.

## Step 4 | Open the .CSV File and Graph That Motha'

## Step 5 | Make Sick Art!