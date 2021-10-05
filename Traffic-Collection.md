This page explains the general steps for collecting network traffic from VR apps.

# Dependencies
The following dependencies have been installed in the provided VM.
- aapt v0.2-27.0.1
- aapt 2:19
- apksigner
- apktool v2.6.0
- gdown 4.0.1
- ChromeDriver 94.0.4606.41 (with Google Chrome 94)
- zipalign

For network traffic collection, we use the AntMonitor version for Android 10. 
Please also run the following command to activate a Python virtual environment (with the right dependencies) before using OVRseen.
```
OVRseen/virtualenv $ source python3_venv.sh
```
We can invoke the `deactivate` command to deactivate the virtual environment.

# App Corpus
We use [Selenium](https://selenium-python.readthedocs.io/getting-started.html) and [ChromeDriver](https://sites.google.com/a/chromium.org/chromedriver/downloads) to crawl the official Oculus and SideQuest app stores. The crawler script will give us the most up-to-date list of all apps in both app stores in the form of CSV files.

## Crawling App Stores
**1)** We first go to the crawler scripts and run the scripts with the option `--links_only` to produce a JSON file that contains all of the links to each app's webpage on an app store. `/usr/bin/chromedriver` is the path to the binary of the installed `chromedriver`.
```
$ cd OVRseen/supplementary_code/store_extraction/
OVRseen/supplementary_code/store_extraction $ python3 extract_oculus.py --links_only /usr/bin/chromedriver . # This produces oculus_links.json.
OVRseen/supplementary_code/store_extraction $ python3 extract_sidequest.py --links_only /usr/bin/chromedriver . # This produces sidequest_links.json.
```

**2)** Then, we re-run the crawler script using the JSON file that contains app webpage links as an input.
```
OVRseen/supplementary_code/store_extraction $ python3 extract_oculus.py -url_file oculus_links.json /usr/bin/chromedriver oculus_apps # This saves each webpage as a JSON file in oculus_apps folder.
OVRseen/supplementary_code/store_extraction $ python3 extract_sidequest.py -url_file sidequest_links.json /usr/bin/chromedriver sidequest_apps # This saves each webpage as a JSON file in sidequest_apps folder.
```
In the case that the script generates errors and stops the crawling, we can try to restart it (or change the input JSON file to start from the problematic link) or change the value for the `time.sleep()` functions (sometimes the webpage is not as responsive). For SideQuest, there might be some changes needed since the website structure often changes.

**3)** Finally, we combine all the JSON files for an app store into a CSV file. At the end, we will have two CSV files, one for each app store.
```
OVRseen/supplementary_code/store_extraction $ python3 third_party_converter.py --variable_headers oculus_apps/ oculus_apps.csv
OVRseen/supplementary_code/store_extraction $ python3 third_party_converter.py --variable_headers sidequest_apps/ sidequest_apps.csv
```
Using the generated CSV files, we can update our list of top apps that were derived from similar lists generated using the crawler script (i.e., `OVRseen/supplementary_materials/list_of_top_apps`).

# Network Traffic
We use [Frida](https://frida.re/) to bypass TLS certificate validation on Quest 2 and [AntMonitor](https://github.com/UCI-Networking-Group/AntMonitor) to capture network traffic in the form of PCAP files.

## Prerequisites
**1)** Please download [AntMonitor's version for `Android 10`](https://github.com/UCI-Networking-Group/AntMonitor/releases/tag/ovrseen_usenix) and compile it as per the provided instructions. Please install the APK file on the Quest 2 device using `adb install <AntMonitor-apk-name>.apk`. We then need to activate the traffic collection switch (can be found when clicking on **the three-horizontal bar sign** on the upper left-hand corner of the app) for the first time: we will be prompted to install AntMonitor's certificate. After accepting the certificate, we can deactivate the traffic collection switch and delete any saved PCAP files on the device's memory (i.e., in `/sdcard/anteater`) by running the following command.
```
$ adb shell "rm -rf /sdcard/anteater/*"
```

**2)** Set up `Frida` libraries, and set up the local keystore that will be used to sign the repackaged app. Please use `password` as the password for the keystore and input arbitrary user information when prompted.
```
$ cd OVRseen/network_traffic_analysis/traffic_collection/apk_processing
OVRseen/network_traffic_analysis/traffic_collection/apk_processing $ ./getlibs.sh
OVRseen/network_traffic_analysis/traffic_collection/apk_processing $ keytool -genkey -v -keystore appmon.keystore -alias mykeyaliasname -keyalg RSA -keysize 2048 -validity 10000
```

**3)** Download the `libunity` zipped file and put it in the `OVRseen/network_traffic_analysis/traffic_collection/cert_validation_bypass` folder and unzip it (into the folder `unity_so_files`). Please ensure that we have enough free space on disk because the size of the folder is going to be around 19GB unzipped.
```
OVRseen/network_traffic_analysis/traffic_collection/cert_validation_bypass $ gdown https://drive.google.com/uc?id=1sQYhb4FlFKMz_LVg4_sZfxmw0N1JQXGX
OVRseen/network_traffic_analysis/traffic_collection/cert_validation_bypass $ unzip unity_so_files.zip
```

## Wireless Testing
We can use the USB-C cable to do the testing. However, if we want to perform a wireless testing, we need to perform the following steps first.

**4)** Connect the USB-C cable to the device. Find the IP address of the device through `adb shell`. Take note of the IP address from the `wlan0` entry.
```
$ adb shell "ip addr show"
```

**5)** Run the following command to restart `adb` to run in `tcpip` mode.
```
$ adb tcpip 5555
```
**6)** Unplug the device and connect to the device by executing the following command.
```
$ adb connect <ip-address-from-step-4-above>:5555
```


## App Downloading
**7)** Run the script `apk_download_utility.py`. The following command will generate the `InstalledAPKs` that will contain the list of apps already installed on the device. The script is going to use this list (if it can find one) as a baseline to download any other app that is not on the list. After plugging in your Oculus Quest 2 device, if you are using our VM, please connect the device by selecting `Quest 2` as a connected USB device. Then, we have to start the adb server using the `sudo` command and from the Quest 2 device, we have to allow the connection as well by confirming through the appearing pop-up window.
```
OVRseen/network_traffic_analysis/traffic_collection/apk_processing $ sudo adb start-server # Then, please confirm through the pop-up window on the Quest 2 device.
OVRseen/network_traffic_analysis/traffic_collection/apk_processing $ python3 apk_download_utility.py InstalledAPKs --apk_dir APKs
```

**8)** Install the apps to test on the Quest 2 device. Please refer to our lists of top apps on Oculus and SideQuest stores in our dataset.

**9)** Re-run the script `apk_download_utility.py` to download the APKs of the newly installed apps. The APK files will be downloaded and stored in the `APKs` folder.
```
OVRseen/network_traffic_analysis/traffic_collection/apk_processing $ python3 apk_download_utility.py InstalledAPKs --apk_dir APKs
```
After downloading the APKs, this script will also generate a CSV file that contains the list of downloaded APKs (i.e., named `app-list-<date-time>.csv`); it maps app names to their respective package names.

## App Experiment
**10)** Take an app to test from the list of downloaded APKs in **step 7)**. Run the script `frida_automate.sh` to repackage and reinstall the app's APK: this script is adapted from [appmon](https://github.com/dpnishant/appmon). For example, the following command is going to run the script for Beat Saber - Demo app. We can download the sample APK for this app (i.e., `com.beatgames.beatsaber.demo.apk`) by executing the following command. This APK can be easily obtained by installing Beat Saber - Demo app, a free app on Oculus, and executing the command `adb pull`.
```
OVRseen/network_traffic_analysis/traffic_collection/apk_processing $ gdown https://drive.google.com/uc?id=1tH7wrLn6XmIdztvcO5SZS1TyWY6jrZUl
```
For every app's APK we repackage, we have to execute the following command (the following example is given for `com.beatgames.beatsaber.demo.apk`).
```
OVRseen/network_traffic_analysis/traffic_collection/apk_processing $ ./frida_automate.sh APKs/obb/ password APKs/com.beatgames.beatsaber.demo.apk
```
This script will also generate a CSV called `apps-under-test.csv` (if there has not been one), and insert the package name that is under test along with information whether it was built using Unity, Unreal, or other architectures.

**11)** Please **disconnect your USB** now for testing of the app. Turn on traffic collection switch on the running AntMonitor.  

**12)** Run the app that is going to be tested; the screen will go dark and sometimes there are pop-up windows asking for permissions (please make sure that we select all options that make the app launch).

**13)** When the screen is dark and nothing else is happening, run `Frida` client to bypass SSL pinnings by running the script `bypass_all_ssl_pinnings.sh`.
```
OVRseen/network_traffic_analysis/traffic_collection/cert_validation_bypass $ ./bypass_all_ssl_pinnings.sh -l unity_so_files -a ../apk_processing/APKs/
```

**14)** Play around with the app (in our experiments we conducted this for around 7 minutes per app) as AntMonitor is collecting network traffic. Methodically, one can test the different menu options: (1) settings, and (2) gameplay (please attempt to try 2-3 different gameplays when possible).

**15)** Stop the app. Press the Oculus button (the one with the Oculus logo) on your controller and click on `Quit`.

**16)** Turn off traffic collection on AntMonitor by clicking on the switch.

**17)** Please **reconnect your USB**. Run the PCAP downloading script `get_pcaps.sh`. This script also uninstalls the APK automatically for you.
```
OVRseen/network_traffic_analysis/traffic_collection/cert_validation_bypass $ ./get_pcaps.sh -d pcaps
```

**18)** Repeat from **step 10)** for the next app's APK, or **step 7)** if we need to download another set of APKs (the Oculus device's memory might not be enough to hold 100 apps, but this has not been tried).