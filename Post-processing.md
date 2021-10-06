This page explains OVRseen's workflow for post-processing the network traffic collected from VR apps.

# Dependencies

The following dependencies have been installed in the provided VM.
- wireshark-common
- tshark

```
$ apt-get install wireshark-common tshark
```

Please also run the following command to activate a Python virtual environment (with the right dependencies) before using OVRseen.
```
OVRseen/virtualenv $ ./python3_venv.sh
OVRseen/virtualenv $ source python3_venv/bin/activate
```

## Post-processing PCAP Files
# Setup
We can use OVRseen to post-process network traffic from new data collection of other VR apps. However, the following steps assume that we use our released datasets.

**1)** Please copy the PCAP files from `pcaps` (i.e., `PCAPs.zip`) in our released datasets. Our `extract_datasets.sh` script should have found and copied the right files into the right locations in OVRseen's directory structure. If this script has not been run, please move `PCAPs.zip` into `post-processing/` and run the following commands to unzip all the PCAP files.
```
OVRseen/network_traffic/post-processing $ unzip PCAPs.zip
OVRseen/network_traffic/post-processing $ cd PCAPs/Oculus-Free/; unzip "*.zip"; cd ../../
OVRseen/network_traffic/post-processing $ cd PCAPs/Oculus-Paid/; unzip "*.zip"; cd ../../
OVRseen/network_traffic/post-processing $ cd PCAPs/SideQuest/; unzip "*.zip"; cd ../../
```

**2)** Please also copy the CSV files that contain app information from both Oculus and SideQuest app stores (i.e., `all_150_top_apps.csv`, `oculus_store_apps.csv`, and `sidequest_store_apps.csv`). These files can be found in `list_of_apps` in our released datasets. Our `extract_datasets.sh` script should have found and copied the right files into the right locations in OVRseen's directory structure. If this script has not been run, please move `all_150_top_apps.csv`, `oculus_store_apps.csv`, and `sidequest_store_apps.csv` into `OVRseen/post-processing/`.

# Running the Post-processing Analysis
**3)** Please run the `process_pcaps.py` script to post-process all the PCAP files collected from 140 VR apps from both app stores.
```
OVRseen/network_traffic/post-processing $ python3 process_pcaps.py PCAPs .
```
When the script finishes, we should find the output file `all-merged-with-esld-engine-privacy-developer-party.csv` in `PCAPs/`. Nevertheless, this output CSV file only contains the statistics for the `Oculus-Paid` apps. To rerun OVRseen's post-processing, one would need around 20GB of RAM and more than 50GB of disk space, while the current VM only has 4GB of RAM and 30GB of disk space. Currently, the `extract_datasets.sh` script only copies and unzips the PCAP files for `Oculus-Paid`. If you can provide enough RAM and disk space for post-processing the entire network traffic dataset, please uncomment these two lines in the `extract_datasets.sh` script
```
#unzip "../network_traffic/post-processing/PCAPs/Oculus-Paid/*.zip" -d ../network_traffic/post-processing/PCAPs/Oculus-Paid/
#unzip "../network_traffic/post-processing/PCAPs/SideQuest/*.zip" -d ../network_traffic/post-processing/PCAPs/SideQuest/
```
and comment out the following two lines in the script.
```
rm -rf ../network_traffic/post-processing/PCAPs/Oculus-Free/
rm -rf ../network_traffic/post-processing/PCAPs/SideQuest/
```

This is the main output of OVRseen's post-processing: **Sections 3.3 and 3.4** were written based on this file; **Tables 1, 2, 3** and **Figure 2** were  generated also based on this file.

# Regenerating Plots and Tables
**4)**
