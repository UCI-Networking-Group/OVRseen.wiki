This page explains OVRseen's workflow for post-processing the network traffic data that was collected from Oculus apps.

# Dependencies

The following dependencies have been installed in the provided VM.
- wireshark

```commandline
$ apt-get install wireshark
```

Please also run the following command to activate a Python virtual environment (with the right dependencies) before using OVRseen.
```commandline
OVRseen/virtualenv $ source python3_venv.sh
```

# Setup

1. You need the OVRseen [Network Traffic Dataset](#TBD) (if you do not already have it)
   1. Save it: `~/Downloads/PCAPs.zip`
   1. Unzip the file
1. You need the OVRseen [App Store CSVs](#TBD) (if you do not already have it)
   1. Save it: `~/Downloads/AppStoreCSVs.zip`
   1. Unzip the file

# Post-processing

1. Make sure you have activated your Python virtual environment.
1. We assume you will have the data in the following directories:
   ```text
   ~/Downloads/PCAPs/Oculus-Free
   ~/Downloads/PCAPs/Oculus-Paid
   ~/Downloads/PCAPs/SideQuest
   ```
   1. Go to each directory above and unzip everything:
   ```commandline
   unzip "*.zip"
   ```
1. We assume you also have:
   ```text
   ~/Downloads/AppStoreCSVs
   ```
1. Run `process_pcaps.py`:
   ```commandline
   OVRseen $ cd OVRseen/network_traffic/post-processing/
   OVRseen/network_traffic/post-processing $ python process_pcaps.py OVRseen/PCAPs ~/Downloads/AppStoreCSVs
   ```
1. When script finishes, you should have `~/Downloads/PCAPs/all-merged-with-esld-engine-privacy-developer-party.csv`.
