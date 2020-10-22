# Sensor SDK User Guide for Windows

(https://github.com/QuanergySystems/quanergy_client/wiki/images/cover-win.png)

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Sensor SDK User Guide for Windows](#sensor-sdk-user-guide-for-windows)
	- [1.	Getting Started](#1-getting-started)
		- [Required Functionality](#required-functionality)
		- [Required Documents](#required-documents)
	- [2.	Accessing the SDK Build Instructions](#2-accessing-the-sdk-build-instructions)
	- [3.	Installing Prerequisite Software](#3-installing-prerequisite-software)
		- [Newer VS 2015 Build](#newer-vs-2015-build)
			- [Visual Studio 2015: Community Edition with Update 3, Visual C++ Installed](#visual-studio-2015-community-edition-with-update-3-visual-c-installed)
			- [CMake Version 3.9.4](#cmake-version-394)
			- [Windows SDK for Windows 8.1](#windows-sdk-for-windows-81)
			- [PCL 1.8.0 All-In-One Installer MSVC2015 x64](#pcl-180-all-in-one-installer-msvc2015-x64)
		- [Older VS 2013 Build](#older-vs-2013-build)
			- [Visual Studio 2013: Community Edition with Update 5](#visual-studio-2013-community-edition-with-update-5)
			- [CMake Version 3.9.4](#cmake-version-394)
			- [Visual C++ Redistributable Packages for Visual Studio 2013](#visual-c-redistributable-packages-for-visual-studio-2013)
			- [PCL 1.8.0 All-In-One Installer MSVC2013 x64](#pcl-180-all-in-one-installer-msvc2013-x64)
	- [4.	Setting Environment Variables](#4-setting-environment-variables)
	- [5.	Downloading the SDK](#5-downloading-the-sdk)
	- [6.	Installing OpenNI and OpenNI2 Libraries](#6-installing-openni-and-openni2-libraries)
	- [7.	Creating Solution Files](#7-creating-solution-files)
	- [8.	Preparing the Executable for Visualizing Data](#8-preparing-the-executable-for-visualizing-data)
	- [9.	Finding the Sensor’s IP Address](#9-finding-the-sensors-ip-address)
	- [10.	Visualizing Data](#10-visualizing-data)
	- [11.	Troubleshooting](#11-troubleshooting)
	- [12.	Using the Code](#12-using-the-code)
	- [Appendix 1: Connecting Without a Router](#appendix-1-connecting-without-a-router)

<!-- /TOC -->

------

***Revision History***

Version	| Date	   | What Changed
------- | -------- | --------
A	   |  10/12/2020 | Released for open-source.

------
## 1.	Getting Started

Open-source Ubuntu<sup>&reg;</sup> is the operating system of choice for Quanergy products. However, the Quanergy LiDAR sensor system offers plenty of flexibility for setting up alternative computing environments for users who prefer a different platform.

Users who prefer collecting and visualizing LiDAR data via the Windows<sup>&reg;</sup> 7 operating system can take the actions explained in this user guide to acquire and use Quanergy’s software development kit (SDK) to achieve a suitable computing environment.

**NOTE:** With this non-Ubuntu environment, users can visualize a basic point cloud, but cannot immediately manipulate it beyond rotating and zooming. However, to manipulate the data in more significant ways, users are welcome to write their own software solutions.

### Required Functionality

The Windows 7 computing environment must be:

 * x86-64 architecture.<br>
 * Capable of initiating a TCP connection with the sensor.

### Required Documents

The latest versions of essential Quanergy user guides are downloadable through these links:

 * *M8<sup>&trade;</sup> Sensor User Guide —* <https://quanergy.desk.com/customer/portal/articles/2687038>

 * *S3<sup>&trade;</sup>-1 and S3-2 User Guide —* <https://quanergy.desk.com/customer/portal/articles/2916055>

 * *Sensor SDK User Guide for Windows —* <https://quanergy.desk.com/customer/portal/articles/2688870>

 * *Q-View<sup>&trade;</sup> User Guide —* <https://quanergy.desk.com/customer/portal/articles/2717074>

Other materials such as data sheets and other user guides are available through:

 * *Documents list —* <https://quanergy.desk.com/customer/portal/articles/2725667>

## 2.	Accessing the SDK Build Instructions

 Depending on how you acquired your sensor, you may need to purchase and/or request access to the SDK source code called `quanergy_client` using this process:

  1.	Email your GitHub username to your support representative with the subject line ***Request GitHub SDK Access***. While you await a response, continue to the next section.

  2.	After the details of your request are confirmed, and you have been given permission by email to access the SDK, refer to Figure 1 while you:

  * Log in to your account at <https://github.com>.

  * Navigate to <https://github.com/QuanergySystems>, where SDK clients are listed.

  * Accept the invitation to join ***QuanergySystems*** by clicking the View invitation button.

  * Click the ***Join QuanergySystems*** button in the confirmation window that appeared.

  * View a confirmation of your acceptance and the populated website.

  3.	Select the `quanergy_client` item, as shown in Figure 1.

 ![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig1-quanergy-repository.png)
**Figure 1. GitHub Quanergy Systems Private Repository**

 On the resulting *QuanergySystems/quanergy_client* page (Figure 2), you can see an upper list of *sample source* code packages and a lower list of OS-specific links to *Build Instructions*, which are associated with the latest release.

 If you prefer other releases or recent pre-releases:

  * Click the *releases* heading to see notes for each release.<br>
  * Click the *branches* drop-down menu to access a specific release listed there.

 ![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig2-quanergy-client-source-code.png)
**Figure 2. GitHub quanergy-client Source Code**

 4.	Determine which version you plan to use, and click its *Build Instructions* link (Figure 2):

 * For Visual Studio 2015, select *Windows 7 VS2015*.<br>
 * For Visual Studio 2013, select *Windows 7 VS2013*.

  The *README* page that opens offers the following:

 * Links to essential software.

 * Steps for installing prerequisite software and environment variables, downloading the source code, configuring the solution, building the code, and testing the build by visualizing the point cloud.

 5.	Follow the steps listed there or continue in this user guide for a detailed approach.

## 3.	Installing Prerequisite Software

In this section, two tested approaches for installing required software are shared:

 * The “Newer VS 2015 Build,” starting below.<br>
 * The "Older VS 2013 Build,” starting on page 21.

**NOTE:** Whenever a computer window pops up to ask if you want to open an executable file or allow the app to make changes, click the Yes button.

### Newer VS 2015 Build

Specific newer versions of various essential software packages were tested and proven to work well with Quanergy’s client-server model via Windows 7 64-bit. If you are missing any of the following four packages.

 * Visual Studio 2015: Community Edition with Update 3, Visual C++ Installed (below)<br>
 * CMake Version 3.9.4 (see page 14)<br>
 * Windows SDK for Windows 8.1 (see page 16)<br>
 * PCL 1.8.0 All-In-One Installer MSVC2015 x64 (see page 18)

Install them in the order above, as instructed below, then update the environment variables as explained on page 28.

#### Visual Studio 2015: Community Edition with Update 3, Visual C++ Installed

*Visual Studio: Community 2015* is Microsoft’s integrated development environment (IDE) that enables the development of cross-platform solutions in native code and managed code formats. If you don’t already have it:

 1.	Download Visual Studio 2015 as follows:

 * Navigate to the following URL in a web browser:
	<https://www.visualstudio.com/vs/older-downloads>

 * In the 2015 section near the top of the webpage, click the *Download* button (Figure 3 top).

 * If you don’t already have a free, perpetual subscription to the *Dev Essentials* program, a window appears where you can sign up and access the application (Figure 3 bottom).

 * This subscription gives you access to the older versions. Click the *Download* button for the *Visual Studio Community 2015 with Update 3* (Figure 4).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig3-visual-studio-version-dev-essentials.png)
**Figure 3. New: VS 2015 Select 2015 Version (top), Subscribe Dev Essentials (bottom)**

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig4-visual-studio-download.png)
**Figure 4. New: VS 2015 Download**

 2.	Navigate to the computer’s Downloads folder where the `en_visual_studio_
community_2015_with_update_3_x86_x64_web_installer_8922963` file was saved, then double-click the file to launch it.

 3.	The *Visual Studio* wizard displays a timer while initializing setup. When complete, the wizard offers several opportunities (Figure 5 left):

 * Confirm that the installation location filepath is: `C:\Program Files (x86)\Microsoft Visual Studio 14.0`

 * Select the *Custom* type of installation, then leave all the options enabled that make sense. It’s especially important to enable C++.

 * Read the *License Terms and Privacy Statement* if you wish.

 * Click the *Install* button.

 4.	The *Visual Studio* window displays *Acquiring* and *Applying* visual timers (not shown). Click the *Launch* button when the process is complete (Figure 5 right).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig5-visual-studio-install-details-launch.png)
**Figure 5. New: VS 2015 Destination, Installation, License/Privacy (left), Launch (right)**

 5.	A *Welcome* window appears. Sign in or sign up for an account, or proceed without signing in by clicking the *Not now, maybe later* link (Figure 6 left).

 6.	A *Start* window appears where you select an environment from the *Development Settings* menu, select a color theme, then click the *Start Visual Studio* button (Figure 6 right).

 7.	Click the X button in the upper right corner to quit Visual Studio.

 8.	Continue to the next section to install the CMake application.

 ![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig6-visual-studio-welcome-start.png)
**Figure 6. New: VS 2015 Welcome/Sign In (left), Setup/Start (right)**

#### CMake Version 3.9.4

CMake Version 3.9.4 is an open-source, cross-platform suite of software tools for building, testing, and packaging software solution files that can be opened in Visual Studio. It supports complicated directory hierarchies and applications that rely on multiple libraries. If you don’t already have it:

 1.	Navigate to the following URL in a web browser (or click the CMake link in the GitHub Build Instructions) to automatically download the application:
	<https://cmake.org/files/v3.9/cmake-3.9.4-win64-x64.msi>

 2.	Navigate to the computer’s *Downloads* folder where the `cmake-3.9.4-win64-x64.msi` file has been saved, then double-click the file to launch the CMake Setup Wizard instructions for installing CMake.

 3.	Click the *Welcome* window’s *Next* button (Figure 7 left).

 4.	Read through the licensing terms if you wish, and when you’re done check the *I accept the terms...* checkbox (Figure 7 right) and click the *Next* button.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig7-CMake-welcom-license-agreement.png)
**Figure 7. New: CMake Welcome (left), License Agreement(right)**

 5.	From the list of installation options that appears, select the second option *Add CMake to the system PATH for all users*, check the *Create CMake Desktop Icon* checkbox, and click the *Next* button (Figure 8 left).

 6.	In the *Destination Folder* window that appears, confirm or update the path for where all CMake-generated files will be stored, and click the *Next* button (Figure 8 right).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig8-CMake-system-path-destination-folder.png)
**Figure 8. New: CMake System PATH (left), Destination Folder (right)**

 7.	In the *Ready to install CMake* window, click the *Install* button (Figure 9 left).

 8.	When the installation has completed, select the *Finish* button (Figure 9 right).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig9-CMake-ready-install-finish.png)
**Figure 9. New: Ready to Install CMake (left), Finish (right)**

 9. Continue to the next section to install the Windows SDK for Windows 8.1.

#### Windows SDK for Windows 8.1

The Windows Software Development Kit (SDK) for Windows 8.1 contains headers, libraries, and tools necessary for creating apps that run on the Windows OS. If you don’t already have it, install it as follows:

 1.	Navigate to the following URL in a web browser (or click the SDK link in the GitHub Build Instructions):
	<https://developer.microsoft.com/en-us/windows/downloads/windows-8-1-sdk>

 2.	On the web page, click the *Install and download* button (Figure 10).

 ![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig10-Windows-SDK-download.png)
**Figure 10. New: Windows SDK Download**

 3.	Navigate to the computer’s *Downloads* folder where the `sdksetup.exe` file has been saved, then double-click the file to launch it.

 4.	In the *Specify Location* window that appears, accept the default installation path by clicking the *Next* button (Figure 11 left).

 5.	In the *Join the Customer Experience Improvement Program (CEIP)* window that appears, make your selections as preferred, and click the *Next* button (Figure 11 right).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig11-Windows-SDK-location-ceip.png)
**Figure 11. New: Windows SDK Specify Location (left), CEIP (right)**

 6.	In the *License Agreement* window that appears, click the *Accept* button (Figure 12 left).

 7.	In the *Select the features...* window that appears, accept defaults, and click the *Install* button (Figure 12 right).

 8.	The *Installing Features* window displays a visual timer, then displays a *Welcome* message when complete (Figure 12 bottom).

 9.	Click the window’s *Close* button (not shown).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig12-Windows-SDK-license-features-welcome.png)
**Figure 12. New: Windows SDK License (left), Features (right), Welcome (bottom)**

 10.	Continue to the next section to install PCL 1.8.0.

#### PCL 1.8.0 All-In-One Installer MSVC2015 x64

*PCL 1.8.0 All-In-One Installer MSVC2015 x64* is an installer for rapidly building a development environment for the open source point cloud library (PCL) of three-dimensional point cloud processing using pre-built binaries with Visual Studio 2015. If you don’t already have it:

 1.	Navigate to the following URL in a web browser (or click the *PCL 1.8.0...* link in the GitHub Build Instructions): <http://unanancyowen.com/en/pcl18>

 2.	On the page that appears, scroll down until you reach the *Visual Studio 2015* section, as shown in Figure 13, and click the *CL 1.8.0 All-in-one Installer MSVC2015 x64* item.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig13-PCL-all-in-one-selection.png)
**Figure 13. New: PCL 1.8.0 All In One Selection**

 3.	You may need to sign into a Microsoft account and set up a OneDrive account.

 4.	Navigate to the computer’s *Downloads* folder where the `PCL-1.8.0-AllInOne-msvc2015-win64` executable file has been saved, then double-click the file to launch it.

 5.	After the *Welcome* message appears, click the *Next* button (Figure 14 left).

 6.	Read the license agreement if you wish, then click the *I Agree* button (Figure 14 right).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig14-PCL-welcome-license.png)
**Figure 14. New: PCL 1.8.0 Welcome (left), License (right)**

 7.	From the list of installation options that appears, select the *Add PCL to the system PATH for all users* option, and click the *Next* button (Figure 15 left).

 8.	In the *Destination Folder* field that appears, confirm the automatically generated path, `C:\Program Files\PCL 1.8.0`, and click the *Next* button (Figure 15 right).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig15-PCL-options-destination.png)
**Figure 15. New: PCL 1.8.0 Options (left), Destination (right)**

 9.	In the *Choose Start Menu Folder* window, confirm that the correct folder name is printed in the field, and click the *Next* button (Figure 16 left).

 10.	In the *Choose Components* window, confirm that the checkboxes for both *PCL* and *3rd Party Libraries* component features are checked, and click the *Install* button (Figure 16 right).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig16-PCL-start-menu-features.png)
**Figure 16. New: PCL 1.8.0 Start Menu Folder (left), Features (right)**

 11.	An *Installing* window displays a visual timer.

 12.	The PCL wizard opens an OpenNI wizard. In the OpenNI Destination Folder window that appears, click the *Install* button (Figure 17 left).

 13.	When a query appears to make sure it’s okay to continue, click the *Install* button.

 14.	When the OpenNI “Completed...” message appears, click the *Finish* button (Figure 17 right) to resume to the PCL wizard.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig17-OpenNI-destination-complete.png)
**Figure 17. New: OpenNI Destination (left), Complete (right)**

 15.	When the PCL wizard’s “Completing...” message appears, click the *Finish* button (Figure 18) to close the installation wizard.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig18-PCL-install-complete.png)
**Figure 18. New: PCL 1.8.0 Install Completion**

 16.	Skip to page 28 to update the environment variables.

### Older VS 2013 Build

Specific older versions of various essential software packages were tested and proven to work well with Quanergy’s client-server model via Windows 7 64-bit. If you are missing any of the following four packages.

 * Visual Studio 2013: Community Edition with Update 5 (see below)<br>
 * CMake Version 3.9.4 (see page 24)<br>
 * Visual C++ Redistributable Packages for Visual Studio 2013 (see page 25)<br>
 * PCL 1.8.0 All-In-One Installer MSVC2013 x64 (see page 27)

Install them in the order above, as instructed below, then update the environment variables as explained on page 28.

#### Visual Studio 2013: Community Edition with Update 5

*Visual Studio: Community 2013* is Microsoft’s integrated development environment (IDE) that enables the development of cross-platform solutions in native code and managed code formats. If you don’t already have it:

 1.	Download Visual Studio 2013 as follows:

 * Navigate to the following URL in a web browser: <https://www.visualstudio.com/vs/older-downloads>

 * In the 2013 section midway down the webpage, click the *Download* button (Figure 3 top, on page 11).

 * If you don’t already have a free, perpetual subscription to the *Dev Essentials* program, a window may appear where you can sign up and access the application (Figure 3 bottom, on page 11).

 * This subscription gives you access to the older versions. Click the *Download* button for the *Visual Studio Community 2013 with Update 5* (Figure 19).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig19-visual-studio-2013-download.png)
**Figure 19. Old: VS 2013 Download**

 2.	Navigate to the computer’s *Downloads* folder where the `en_visual_studio_
community_2013_with_update_6_x86_6816332` file was saved, then double-click the file to launch it.

 3.	The *Visual Studio* wizard displays a timer while initializing setup. When complete, the wizard offers several opportunities (Figure 20 left):

 * Confirm that the installation location filepath is `C:\Program Files (x86)\Microsoft Visual Studio 12.0`

 * Read the *License Terms* and *Privacy Policy* if you wish, click the *I agree* checkbox.

 * Click the *Next* button that appears.

 4.	The next *Visual Studio* window appears and recommends *Optional features to install* (Figure 20 right). Click the *Select All* checkbox (or select all items that make sense), then click the *Install* button.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig20-visual-studio-2013-destination-license-privacy-features.png)
**Figure 20. Old: VS 2013 Destination/License/Privacy (left), Features (right)**

 5.	The Visual Studio window displays Acquiring and Applying visual timers (Figure 21 left). Click the Launch button when the process is complete (Figure 21 right).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig21-visual-studio-2013-acquire-apply-launch.png)
**Figure 21. Old: VS 2013 Acquiring/Applying (left), Launch (right)**

 6.	After a wait, a *Welcome* window appears. Sign in or sign up for an account, or proceed without signing in by clicking the *Not now, maybe later* link (Figure 22 left).

 7.	A *Visual Studio* startup window appears. Select an environment from the *Development Settings* drop-down menu, then select a color theme (Figure 22 right).

 8.	After making selections, click the *Start Visual Studio* button (Figure 22 right).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig22-visual-studio-20130welcome-signin-setup-start.png)
**Figure 22. Old: VS 2013 Welcome/Sign In (left), Setup/Start (right)**

 9.	The Visual Studio application opens with a *Start Page* window of relevant news links (Figure 23). Click the application window’s upper right X button to quit Visual Studio.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig23-visual-studio-2013-start-page.png)
**Figure 23. Old: Visual Studio Start Page Tab**

10.	Continue to the next section to install the CMake application.

#### CMake Version 3.9.4

The installation of *CMake Version 3.9.4* was previously explained. If you don’t already have it installed on your host computer:

 * Complete the “CMake Version 3.9.4” instructions starting on page 14.

 * Continue with the “Visual C++ Redistributable Packages for Visual Studio 2013” section starting on page 25.

#### Visual C++ Redistributable Packages for Visual Studio 2013

`Visual C++ Redistributable Packages for Visual Studio 2013` provides the run-time components that are necessary to run C++ applications that are built through the Visual Studio 2013 IDE. If you don’t already have it:

 1.	Open the following URL in a web browser:
 	<https://www.microsoft.com/en-us/download/details.aspx?id=40784>

 2.	On the homepage for that software, select a preferred language, then click the *Download* button, as shown in Figure 24.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig24-visual-cplusplus-redist-packages.png)
**Figure 24. Old: Visual C++ Redist. Packages Home Page**

 3.	In the *Choose the download...* window that appears, select the *vcredist_x64.exe* option, and click the *Next* button (Figure 25).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig25-visual-cplusplus-redist-request-download.png)
**Figure 25. Old: Visual C++ Redist. Packages Request Download**

 4.	Navigate to the computer’s *Downloads* folder where the `vcredist_x64.exe` file has been saved, then click the file to launch it.

 5.	Read through the license terms and conditions if you wish, check the checkbox agreeing to them, and click the *Install* button to begin the automatic installation process (Figure 26 left).

 6.	When installation is complete and the *Setup Successful* message appears, click the *Close* button (Figure 26 right).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig26-visual-cplusplus-redist-terms-success.png)
**Figure 26. Old: Visual C++ Redist. Packages Terms/Conditions (left), Success (right)**

#### PCL 1.8.0 All-In-One Installer MSVC2013 x64

*PCL 1.8.0 All-In-One Installer MSVC2013 x64* is an installer for rapidly building a development environment for the open source point cloud library (PCL) of three-dimensional point cloud processing using pre-built binaries with Visual Studio 2013. If you don’t already have it:

 1.	Navigate to the following URL in a web browser (or click the *PCL 1.8.0...* link in the GitHub Build Instructions):  <http://unanancyowen.com/en/pcl18>

 2.	On the page that appears, scroll down until you reach the *Visual Studio 2013* section, as shown in Figure 13, and click the *PCL 1.8.0 All-in-one Installer MSVC2013 x64* item.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig27-PCL-180-all-in-one.png)
**Figure 27. Old: PCL 1.8.0 All In One Selection**

 3.	You may need to sign into a Microsoft account and set up a OneDrive account.

 4.	Navigate to the computer’s *Downloads* folder where the `PCL-1.8.0-AllInOne-msvc2013-win64.exe` file was saved, then double-click the file to launch it.

 5.	Complete the “PCL 1.8.0 All-In-One Installer MSVC2015 x64” instructions starting with Step 5 on page 13. The screenshots reference 2015 instead of 2013, but the sequence is the same with one exception: the wizard may not enable installation of the OpenNI libraries. (You will have the opportunity to install them later, as instructed on page 34.)

 6.	Continue with the “Setting Environment Variables” section starting on page 28.

## 4.	Setting Environment Variables

Set a few user variables and system variables. In Windows 7, for example:

 1.	Click the Microsoft Start icon (https://github.com/QuanergySystems/quanergy_client/wiki/images/fig27-PCL-180-all-in-one.png) and right-click the *Computer* item to reveal the *Open* context menu (Figure 28).

 2.	From the *Open* menu, select the *Properties* item (Figure 28).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig28-Windows7-context-menu-properties.png)
**Figure 28. Windows 7 Context Menu for Properties**

 3.	In the *Control Panel Home* window that appears (Figure 29), select the *Advanced system settings* item.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig29-windows7-control-panel.png)
**Figure 29. Windows 7 Control Panel Home**

 4.	In the *System Properties* window that appears (Figure 30 left):

 a.	Select the *Advanced* tab.<br>
 b.	Select the *Environment Variables* button.

 5.	In the *Environment Variables* window that appears:

  a.	In the upper *User variables for &lt;username&gt;* section (Figure 30 right), click the *New* button.<br>
  b.	The New User Variable pop-up window appears (Figure 30 bottom):

    * In the *Variable name* field, type `PCL_Root`<br>
    *	In the *Variable value* field, type `C:\Program Files\PCL 1.8.0`<br>
    *	Click the *OK* button to apply the change and close the New User Variable window.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig30-windows7-properties-environment-new-user.png)
**Figure 30. Windows 7 System Properties (left) &gt; Environment (right) &gt; New User (bottom)**

 6.	In the *Environment Variables* window (Figure 31):

 a.	Scroll through the lower *System variables* section, then select the *Path* variable.<br>
 b.	Click the *Edit* button.<br>
 c.	In the *Edit System Variable* pop-up window that appears, append the following list of directories applies (separated by semicolons) to the path that is already in the *Variable value* field:

  For Visual Studio 2015:

   ```
   ;%OPENNI2_REDIST64%
   ;%PCL_ROOT%\bin
   ;%PCL_ROOT%\3rdParty\VTK\bin
   ;%PCL_ROOT%\3rdParty\FLANN\bin
   ;C:\
   ;C:\Program Files\CMake\bin
   ;C:\Program Files\OpenNI\Bin64
   ;C:\Program Files\PCL 1.8.0
   ;C:\Program Files\PCL 1.8.0\3rdParty\VTK\bin
   ```

  For Visual Studio 2013:

   ```
   ;%OPENNI2_REDIST64%
   ;%PCL_ROOT%\bin
   ;%PCL_ROOT%\3rdParty\VTK\bin
   ;%PCL_ROOT%\3rdParty\FLANN\bin
   ;C:\Program Files\PCL 1.8.0\3rdParty\VTK\bin
   ```

 d.	Click the *OK* button in the *Edit System Variable* window to apply the change and close the window.

 e.	Click the *OK* button in the *Environment Variables* window to close it.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig31-windows7-system-variables-edit.png)
**Figure 31. Windows 7 System Variables Section and Edit System Variable**

 7.	In the *System Properties* window (Figure 30 left), click the *OK* button to close it.

 8.	Reboot the computer.

## 5.	Downloading the SDK

Now that prerequisites are complete, refer to Figure 32 and download the sensor SDK:

 1.	Navigate to the GitHub *QuanergySystems/quanergy_client* page, which includes an upper list of sample source code packages and a lower list of OS-specific *Build Instruction* links.

 2.	Click the green *Clone or download* button to download the source code to the Local Disk (C:) drive.

 3.	In the dialog box that appears, select the *Download Zip* button.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig32-git-quanergy-client-source-code.png)
**Figure 32. GitHub quanergy_client Source Code**

 4.	Navigate to the computer’s *Downloads* folder where the `quanergy_client-master` zip file has been saved.

 5.	Extract the source code as follows:

 * Right-click the zipped file, then select *Extract All* from the menu that pops up.<br>
 * In the browser window that appears, navigate to the Local Disk (C:) drive.<br>
 * Click the *Select Folder* button.<br>
 * Click the *Extract* button.

 6.	Navigate to the Local Disk (C:) drive, and open the extracted folder:
`C:\Quanergy_client-master\`

 7.	In that folder (Figure 33), right-click or press Ctrl+Shift+N, then select the menu items to make a new folder.

 8.	At the highlighted text, type a name for the empty folder, which must be called `Build` (Figure 33).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig33-sdk-quanergy-client-build-path.png)
**Figure 33. SDK quanergy_client Build Path**

## 6.	Installing OpenNI and OpenNI2 Libraries

The OpenNI and OpenNI2 libraries are essential, and they should have already been installed when you downloaded PCL 1.8.0 (page 18). However, sometimes they get skipped, so you can make sure by installing them directly, one at a time, as follows:

 1.	Open the following URL in a web browser to automatically download OpenNI:
 <http://openni.ru/wp-content/uploads/2013/11/OpenNI-Win64-1.5.7.10-Dev.zip>

 2.	Navigate to the computer’s *Downloads* folder where the zip file was saved.

 3.	Double-click the zip file, then double-click the file inside to launch the setup wizard.

 4.	In the *Destination Folder* window that appears, confirm the automatically generated path or change it, then click the *Install* button (Figure 34 left).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig34-OpenNI-destination-folder-install-confirm.png)
**Figure 34. OpenNI Destination Folder (left), Installation Confirmation Query (right)**

 5.	In the *Windows Security* window that pops up to confirm your intent to proceed, click the *Install* button (Figure 34 right).

 6.	During the rapid installation process:

 * A visual timer indicates the remaining time.<br>
 * An error message may indicate the library is already installed.

 7.	When the installation process is complete, the Completed the *OpenNI...* window appears. Click the *Finish* button (Figure 35).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig35-OpenNI-complete-setup.png)
**Figure 35. OpenNI Completing the Setup**

 8.	Repeat the above steps of this procedure to install the OpenNI2 library, substituting the following URL in Step 1 above. The Setup Wizard windows are nearly identical.
 <http://openni.ru/wp-content/uploads/2013/01/OpenNI-Windows-x64-2.1.0.zip>

 9.	Continue to the next section to create the solution files.

## 7.	Creating Solution Files

Configure CMake to convert cmake files into Visual Studio solutions, as follows.

**NOTE:** CMake uses forward slashes in its filepaths.

 1.	Open the CMake application from the Microsoft Start menu or by double-clicking the CMake icon (https://github.com/QuanergySystems/quanergy_client/wiki/images/icon-cmake-app.png)  installed on the dock.

 2.	In the CMake window (Figure 36), set two specific directories:

 * In the *Where is the source code* field, type or *Browse* to the path for the quanergy_client:
`C:/quanergy_client-master`

 * In the *Where to build the binaries* field, type or *Browse* the filepath to the Build folder:
`C:/quanergy_client-master/Build`

 * Click the *Configure* button.

 ![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig36-cmake-set-filepath-add-entries.png)
**Figure 36. CMake Set Filepaths and Add Entries**

 3.	In the *CMake* window’s menu bar, click the *Add Entry* button (Figure 36).

 4.	In the *Add Cache Entry* window that appears (Figure 37), repeat the following steps for each applicable variable defined in Table 1:

 * In the *Name* field, type the name.<br>
 * In the *Type* pull-down menu, select `PATH` or `BOOL`.<br>
 * In the *Value* field, enter the value, which is a filepath or a checkmark (for true).<br>
 * Click the *OK* button to save the variable definition and put away the window.


  5.	In the *CMake* window, click the *Configure* button (Figure 36).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig37-cmake-add-cache-bool-type-path-type.png)
**Figure 37. CMake Add Cache Entry Window with BOOL Type (left), PATH Type (right)**

**Table 1. Variable Definitions for Boost Installation**

Name	| Type	| Value	| Example
------|:-----:|-------|--------
Boost_USE_STATIC_LIBS	| BOOL	| &#10004; (Check the Boolean check box for True)	| Figure 37 left
BOOST_LIBRARYDIR	| PATH	| C:/Program Files/PCL 1.8.0/3rdParty/Boost/lib	|
BOOST_INCLUDEDIR	| PATH	| C:/Program Files/PCL 1.8.0/3rdParty/Boost/include/boost-1_61	| Figure 37 right

 6.	For first-time users, or when the `Build` folder is empty, the *Specify the generator* window pops up (Figure 38).

 * Click and drag the pull-down menu to specify the appropriate generator:

  - For Visual Studio 2015, select *Visual Studio 14 2015 Win64*<br>
  - For Visual Studio 2013, select *Visual Studio 12 2013 Win64*

 * Select the *Use default native compilers* radio button.

 * Click the *Finish* button (Figure 38) to apply the selections and close the window.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig38-cmake-generator-window.png)
**Figure 38. CMake Specify the Generator Window**

 7.	Observe that the configuration takes place so that values and any warnings are updated and displayed in red in the lower section of the *CMake* window (Figure 39).

 8.	Click the *Generate* button in the *CMake* window (Figure 39) to build the solution files of `quanergy_client` for Visual Studio. They are automatically saved in the `Build` folder.

 9.	Click the X button in the upper right corner to quit *CMake*.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig39-cmake-config-libraries.png)
**Figure 39. CMake Configure Libraries**

## 8.	Preparing the Executable for Visualizing Data

In order to collect data, you need to have an All Build project open and running, as explained below:

 1.	Open the Visual Studio application from the Microsoft Start menu (Figure 40).

 * The Visual Studio application window opens with a *Start Page* window of relevant news links (Figure 23). Click *Start Page* tab’s X button to close the news tab.

 * Figure 40 calls out important GUI features of the application as it will look later in the process.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig40-visual-studio-app-window-menu-bar.png)
**Figure 40. Visual Studio Application Window (bottom) with Enlarged Menu Bar (top)**

 2.	In the upper left corner of the menu bar, click the *File* menu, hover over the menu’s *Open* item, and select the *Project/Solution...* item, as shown in Figure 41.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig41-visual-studio-open-project-solution.png)
**Figure 41. Visual Studio Opening a Project/Solution**

 3.	In the *Open Project* window that appears (Figure 42), navigate to `C:\quanergy_client-master\Build\ALL_BUILD` and click the *Open* button.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig42-visual-studio-open-all-build-project.png)
**Figure 42. Visual Studio Opening the All Build Project**

 4.	The *Solution Explorer* window and *Properties* window (Figure 40) now populate the right side of the screen. If they do not appear:

 * Click the *Window* tab in the menu bar (Figure 41).<br>
 * From the drop-down menu, select the *Reset Window Layout* item.<br>
 * From the *Are you sure you want to...* dialog box, click the *Yes* button.

 5.	**For the Debug Build.** On the menu bar are two white fields (Figure 40):

 * If the *Debug* item is not visible in the left white field (called the *Solution Configurations* field when you hover over it), click that field’s down arrow, and select the *Debug* item in the drop-down menu, so that it is displayed as shown in Figure 40.

 * In the *Solution Explorer* window, right-click the `ALL_BUILD` solution, and select the *Build* item from the pop-up menu (Figure 43). The Visualizer application is placed in `C:\quanergy_client-master\Build\Debug\` (Figure 44 top).

 * If any errors are produced when building the Debug version of the visualizer, step through the code using the Debugger, and fix them before creating the Release version.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig43-visual-studio-choose-all-build-project.png)
**Figure 43. Visual Studio Choose All Build Project**

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig44-visual-studio-visualizer-app-debug-release.png)
**Figure 44. Visual Studio Visualizer Application in Debug (top), Release (bottom) Folders**

 6.	**For the Release Build.** On the menu bar:

 * Open the drop-down menu in the *Solution Configurations* field and change the selected item from *Debug* to *Release*, as shown in Figure 40.

 * In the *Solution Explorer* window, right-click the `ALL_BUILD` solution, and select the *Build* item from the pop-up menu (Figure 43). The Visualizer application is placed in `C:\quanergy_client-master\Build\Release\` (Figure 44 bottom).

 7.	By now, the quanergy_client-master Build folder should have all items shown in Figure 45.

 8.	Click the X button in the upper right corner to quit Visual Studio.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig45-quanergy-client-master-build-folder.png)
**Figure 45. Contents of quanergy_client-master Build Folder**

## 9.	Finding the Sensor’s IP Address

To visualize data through the PCL CloudViewer or other applications, you must know the sensor’s IP address. Quanergy’s free, downloadable Q-View application allows you to discover the IP address, as well as to reveal diagnostic information, visualize data, record data, and calibrate sensors.

Instructions for making a sensor detectable to the host computer via a router, discovering the IP address, and so forth are provided in the *Q-View User Guide*, downloadable from <https://quanergy.desk.com/customer/portal/articles/2717074>. In addition:

 * If you want to connect directly to the computer without a router, follow the instructions in Appendix 1, which starts on page 51.

 * If you prefer an alternative method for discovering a dynamically assigned IP address — such as executing the `ipconfig` command (to discover subnet mask and gateway of the connected host machine, router, and sensor) and a third party application (such as *Advanced IP Scanner*, free at <http://www.advanced-ip-scanner.com/>) — you may need to know the following about Quanergy sensors:

 *	The first six digits of the MAC addresses are D4:C9:B2.<br>
 *	The last six digits of the MAC address (e.g., 00:12:8D) are the sensor’s abbreviated QP serial number without the leading zeroes (e.g., QP128D), which is stated on a sticker affixed to the sensor.

 1.	When everything is in place, open a command line interface, and execute the following command to confirm that there is communication between the host computer and the sensor:

	`ping` &lt;*sensor ip address*&gt;

  The `ping` command is shown with its example result in Figure 46.

 2.	The sensor’s router-assigned IP address should remain the same unless you unplug it from the router and plug it back into the router or another network port. To prevent such dynamic changes to the sensor’s IP address, we recommend that you assign a static IP address to the sensor, as explained in the “Managing the Sensor” section’s “Edit Network” instructions in the *M8 Sensor User Guide*, which is downloadable from <https://quanergy.desk.com/customer/portal/articles/2687038>.

 3.	Then, if you prefer, you can connect the sensor directly to the computer through its network port. You will need to configure the network port and assign the computer a static IP address that is on the same gateway as the sensor’s static IP address, as explained in Appendix 1, which starts on page 51.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig46-ping-command-confirm-connection.png)
**Figure 46. Ping Command to Confirm Connection**

## 10.	Visualizing Data

The Visualizer application created in Visual Studio uses the quanergy_client to establish a TCP connection and begin collecting the sensor's status information and range data packets.

 1.	Open a command line interface, and navigate to this directory:

	`C:\quanergy_client-master\Build\Release`

  where the Release build of the Visualizer application is located (Figure 44 bottom).

 2.	Launch the PCL Cloud Viewer at the command line by executing the following command, substituting the sensor’s actual IP address for the italicized term.

	`visualizer --host *xx.xx.xx.xx*`

  An example of the command line is shown in Figure 47.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig47-pcl-cloud-viewer-launch.png)
**Figure 47. PCL Cloud Viewer Launch**

 3.	After a brief delay of up to thirty seconds, verify that the data packets are displayed as a point cloud, which automatically appears in the PCL Cloud Viewer, as shown in Figure 48, for example.

 4.	If the point cloud doesn’t appear, move or rotate the mouse wheel to pop the X, Y, Z axes, and then the point cloud, into view.

  **NOTE:** The PCL CloudViewer is only one way to visualize the data packets, and users may recall or record the data packets in different formats.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig48-pcl-cloud-viewer-default-mouse-adjusted.png)
**Figure 48. PCL Cloud Viewer in Default (left) and Mouse-Adjusted (right) Views**

 5.	At the command line, press Control+C to stop all visualization processes.

  Clicking the X button in the upper right corner is another way to stop visualization, but it may also generate a notification, as shown in Figure 49. If necessary, click the *Close program* button to quit the application.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig49-pcl-cloud-viewer-termination-notice.png)
**Figure 49. PCL Cloud Viewer Termination Notification**

## 11.	Troubleshooting

If you discover, after installing all the prerequisite software, that CMake solutions don’t compile properly, you may need to repair or modify the Visual Studio installation, as follows:

 1.	Quit Visual Studio by clicking the X button in the upper right corner if it’s currently running.

 2.	Start the Visual Studio installer by navigating to the *Downloads* folder and double-clicking the relevant installer:

 2015:

  `en_visual_studio_community_2015_with_update_3_x86_x64_web_installer_8922963`

 2013:

  `en_visual_studio_community_2013_with_update_6_x86_6816332`

 3.	When the wizard offers options, try the following:

 * **Repair.** Click the *Repair* button, and after installation concludes, check if that solves the problem.

 * **Modify.** Click the *Modify* button, select most if not all of the features, and after installation concludes, check if that solves the problem.

4.	Call support if necessary.

## 12.	Using the Code

Some questions that have been asked and answered about the SDK include the following:

 1.	**Q:** Why does the code initialize `last_azimuth` to 65000?

 **A:** The `last_azimuth` is set to an arbitrary number, which for historic reasons happens to be 65000. Once the sensor starts, it will have a new, significant value.

 2.	**Q:** In your code, `packet_counter` is never initialized, only incremented. Is that okay?

 **A:** Actually, the `packet_counter` is initialized in `PointCloudGeneratorM8()` with 0.

 3.	**Q:** Is it possible for the M8 sensor to spin in two directions? We saw an `if(spin)` in the m8client code and weren't sure why that was there.

 **A:** No, our M8 sensor rotates in only one direction. We are working on this feature, but right now we cannot change the spin direction.

 4.	**Q:** What is `bool spin` for? Can the sensor scan while not spinning?

 **A:** The `bool spin` was there because we could not control the spin direction in an early version. Please use the newest version of the SDK.

 5.	**Q:** How is the `intensity` measurement from LiDAR represented?

 **A:** LiDAR intensity is a unit less measure of the return strength of the laser. It is related to target reflectivity, among other things.

 6.	**Q:** Can we adjust the code to get ALL returns, or to get only one return?

 **A:** It may be more convenient to adjust the number of returns through the GUI discussed in the *M8 Sensor User Guide*, “Managing the Sensor **&gt;** Edit Settings **&gt;** Return Data Select” section, <https://quanergy.desk.com/customer/portal/articles/2687038>. However, the launch file that comes with the SDK includes a `return` argument, so you could just amend it to `return:=all` or substitute the preferred value `1`, `2`, or `3`. These return values are defined in the *M8 Sensor User Guide*, “Multiple Returns” section.

## Appendix 1: Connecting Without a Router

If you prefer to connect your sensor directly to the computer, instead of through a router, make sure you assign a static IP address to the sensor first (Figure 50), as explained in the “Managing the Sensor” section’s “Edit Network” instructions in the *M8 Sensor User Guide*, <https://quanergy.desk.com/customer/portal/articles/2687038>.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig50-static-ip-window-sample-values.png)
**Figure 50. Static IP Pop-Up Window with Good Sample Values**

**NOTE:** It is possible to configure a DHCP server so that the sensor doesn’t need to have a static assignment, but that is not explained in this user guide.

You must then set up the computer’s network port as follows, referring to Figure 51:

 1.	Connect the sensor to the computer’s network port.

 2.	In your Windows host machine, open the *Control Panel* item, and select the *Network and Internet* item, then the *Network Connection* item.

 3.	In the *Network Connections* window, select the *Local Area Connection* tab.

 4.	In the *Local Area Connection Properties* dialog box, select the *Networking* tab, and click the *Configure* button.

 5.	In the *Internet Protocol Version 4 (TCP/IPv4) Properties* dialog box, fill in the values as follows, and refer to the good sample values shown in Figure 50 and Figure 51 to make sure the sensor and the Windows host computer share the same local area network gateway, such as 10.0.0:

 * Select the U*se the following IP address* radio button.

 * In the *IP address* field, type a static address for the computer, with the shared gateway (e.g., 10.0.0) and a host address that is any number from 2-254 that is available, that is, does not conflict.

 * In the *Subnet mask* field, type the subnet that both computer and sensor are on.

 * In the *Default gateway* field, after the shared gateway (e.g., 10.0.0), the last field is typically 1.

 * Select the *OK* button to apply the changes and close the dialog box.

 6.	In the *Local Area Connection Properties* dialog box, select the *OK* button to close the box.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig51-subnet-mask-gateway-sample-values.png)
**Figure 51. Setting Subnet Mask and Gateway with Good Sample Values**

 7.	Open a command line interface, then execute the following command to confirm that there is communication between the host computer and the sensor.

	`ping` &lt;*sensor ip address*&gt;

   A successful result is shown in Figure 46.

--------------

***Notices***

Copyright &copy; 2018, Quanergy Systems, Inc. All rights reserved.

This document is protected by copyright law, whereby all rights established therein remain with Quanergy Systems, Inc. Reproduction of this document or parts of this document is only permissible within the limits of the legal determination of Copyright Law. Alteration or abridgment of the document is not permitted without the explicit written approval of Quanergy.

The Quanergy logo is a trademark of Quanergy Systems, Inc. All other trademarks or registered trademarks are the property of their respective owners.

Specifications are subject to change without notice.

ISO 9001:2008 Certified

***Contact***

Quanergy Systems, Inc.<br>
482 Mercury Drive<br>
Sunnyvale, CA 94085-4706<br>
http://quanergy.com

For purchases made directly from Quanergy contact: support@quanergy.com

For purchases from a third party such as
value-added reseller/system integrator:
contact them for support


(https://github.com/QuanergySystems/quanergy_client/wiki/images/q-symbol-white-bg.png)
