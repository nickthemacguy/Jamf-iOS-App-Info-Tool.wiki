Welcome to the Jamf iOS App Info Tool Guide!

# Jamf iOS App Info tool 
This tool was created to allow a Jamf Pro administrator to export a CSV containg the App name and scoping information  on all of thier iOS App's in their Jamf Pro Server

To get started follow the below instructions.

## Getting started 
**First, Download the ZIP of this repository by selecting "Clone or download" then "Download ZIP"**
![](https://github.com/nickthemacguy/Jamf-iOS-App-Info-Tool/blob/master/wiki-images/0%2C%20download.png)

**Once the ZIP file has downloaded, decompress it & open the new folder.**
![](https://github.com/nickthemacguy/Jamf-iOS-App-Info-Tool/blob/master/wiki-images/1%2C%20decompress.png)

**Now right click the  the "Jamf iOS App Info Tool.app" file in the folder, and then select open**
![](https://github.com/nickthemacguy/Jamf-iOS-App-Info-Tool/blob/master/wiki-images/2%2C%20right%20click%20open.png)

**You will be prompted for your Jamf Pro Server URL. Enter it in the format of https://pizza.jamfcloud.com     Do not include any "/" after your domain.**
![](https://github.com/nickthemacguy/Jamf-iOS-App-Info-Tool/blob/master/wiki-images/3%2C%20url.png)

**Now enter your Jamf Pro Username (Must be a user that has read privlidges on the Jamf Pro Activation Code, this is how the script checks authentication)**
![](https://github.com/nickthemacguy/Jamf-iOS-App-Info-Tool/blob/master/wiki-images/4%2C%20username.png)

**Now enter your password.**
![](https://github.com/nickthemacguy/Jamf-iOS-App-Info-Tool/blob/master/wiki-images/5%2C%20password.png)

**If your authentication was sucsesfull the program will begin to run and you can see its progress as shown below.** 
![](https://github.com/nickthemacguy/Jamf-iOS-App-Info-Tool/blob/master/wiki-images/6%2C%20status%20window%20.png)

**Once the process is completely your .csv file will open (It is also saved to the desktop in the format of datestamp-applist.csv)**
![](https://github.com/nickthemacguy/Jamf-iOS-App-Info-Tool/blob/master/wiki-images/7%2C%20open%20csv.png)

# Errors
**If you see the below error, it means either your URL or Authentication information was invalid. Or your account does not have the needed permissions to view the Activation Code & Mobile Device App information. It's suggested to use a full admin account.**
![](https://github.com/nickthemacguy/Jamf-iOS-App-Info-Tool/blob/master/wiki-images/error%20auth.png)


#Questions? Issues? Contact @nicholasmcdonald on the MacAdmins slack