# INSTALLATION
## SOFTWARE
For our project, we used Android Studio as the developing environment and SQLite for database operations. We also used Java for back-end and XML for front-end development.
## DEVELOPER SETTINGS
All Android mobile phones have a hidden feature called “Developer Settings”. You must enable this feature in order to install our application. 

Before you can enable Developer options on your Android phone or tablet, you'll first need to find your phone's build number. On most phones, you can simply type build number into the search field, but here's how to find it on a few popular devices:

**Google Pixel**:Settings > System > About phone > Build number 

**Samsung Galaxy S8 and later:** Settings > About phone > Software information > Build number 

**LG G6 and later**: Settings > About phone > Software info > Build number 

**HTC U11 and later**: Settings > About > Software information > More > Build number 

**OnePlus 5T and later:** Settings > About phone > Build number 

Once you’ve found the screen with your Build number, you'll need to tap on it seven times. That's right: seven times. After a few taps, you'll see a small pop-up alert telling you that "You are now X steps away from being a developer" with a number that counts down with every additional tap. 

After the seventh tap, a message will appear telling you that "You are now a developer!" and the Developer options will be unlocked as an option in Settings.

After all, you need to find “USB Debugging” feature and turn it on.

## ANDROID STUDIO
You need to have Android Studio program on your PC to install our application. You can find many guides for installing Android Studio.
Because it’s too long to explain, I will put a link here: https://developer.android.com/studio/install
After the installation part, you need to launch the program and you will encouter with the window shown at Figure 1.1.

 ![](https://github.com/alpekin98/ceng396-software-engineering/blob/dev/installation%201.png)

Figure 1.1 : Android Studio Launcher


Click on “Open an existing Android Studio project” button and select the downloded file ( You need to extract the files from rar file).
Now whole source code will be opened. Before installation, you need to build the project once. You must click the ![](https://github.com/alpekin98/ceng396-software-engineering/blob/dev/installation%202.png) button to build the project. And then you need to click the ![](https://github.com/alpekin98/ceng396-software-engineering/blob/dev/installation%203.png) button to install application. A window will popup after you clicked the ![](https://github.com/alpekin98/ceng396-software-engineering/blob/dev/installation%203.png) button which is at Figure 1.2.

![](https://github.com/alpekin98/ceng396-software-engineering/blob/dev/installation%204.png)

Figure 1.2 : Deployment Target Screen


**!!! YOU MUST PLUG YOUR PHONE TO YOUR PC TO SEE YOUR CONNECTED DEVICES !!!**

After all, click on OK button and application will be installed to your phone.


## GITHUB
**Alparslan Merthan Karadeniz**
* InfoPage.java
* LoginScreen.java
* MainMenu.java
* ProjectContract.java
* activity_info_page.xml
* activity_login_screen.xml
* activity_main_menu.xml

**Arınç Alp Eren** 
* DatabaseHelper.java
* RecyclerViewDBHelper.java
* TeacherInfo.java
* MainActivity.java
* activity_main.xml
* activity_teacher_info.xml
* attendance_recycler_view.xml

** Kaan Önder **
* ProjectAdapter.java
* AttendanceList.java
* MainActivity.java
* activity_main.xml
* activity_attendance_list.xml
* nfc_tech_filter.xml
* string.xml