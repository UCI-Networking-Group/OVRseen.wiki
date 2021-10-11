# OVRseen

![](https://user-images.githubusercontent.com/15645481/135160142-bbfc2fcc-9341-43c8-a98d-0869bf3ee191.png)

The above figure is the overview of OVRseen (please see **Figure 1** in our paper). It describes the parts of OVRseen as the following (please consult our paper for more information on each part).

## Network Traffic
* [**Traffic collection:**](https://github.com/UCI-Networking-Group/OVRseen/wiki/Traffic-Collection) **(1)** we obtain raw data in PCAPNG and JSON.
* [**Post-processing:**](https://github.com/UCI-Networking-Group/OVRseen/wiki/Post-processing) **(2)** we extract data flows _<app, data type, destination>_; and **(3)** we analyze them w.r.t. data types and ATS ecosystem.

## Privacy Policy
* [**Network-to-policy consistency:**](https://github.com/UCI-Networking-Group/OVRseen/wiki/Network-to-Policy-Consistency) **(4)** we build VR-specific data and entity ontologies, informed both by network
traffic and privacy policy text; and **(5)** we extract collection statements _<app, data type, entity>_ from the privacy policy; **(6)** using our improved PoliCheck, we map each data flow to a collection statement, and we perform
network-to-policy consistency analysis.
* [**Purpose extraction:**](https://github.com/UCI-Networking-Group/OVRseen/wiki/Purpose-Extraction) **(7)** we translate the sentence containing the collection statement into a text
segment that Polisis can use to extract the data collection purpose.

The individual Wiki pages explain how to run each part of OVRseen in detail. Please also check out the corresponding directories in this repository: `OVRseen/network_traffic` and `OVRseen/privacy_policy`.

Please visit the page [Try OVRseen Yourself](https://github.com/UCI-Networking-Group/OVRseen/wiki/Try-OVRseen-Yourself) to quickly run and see OVRseen in action.

## Supplementary Code
We also release some [supplementary code](https://github.com/UCI-Networking-Group/OVRseen/wiki/Traffic-Collection#app-corpus). We wrote scripts that use [Selenium](https://selenium-python.readthedocs.io/getting-started.html) and [ChromeDriver](https://sites.google.com/a/chromium.org/chromedriver/downloads) to crawl the app stores. Please look into `OVRseen/supplementary_code` and [this Wiki page about our app corpus](https://github.com/UCI-Networking-Group/OVRseen/wiki/App-Corpus). This corresponds to the description of app stores and app selection in **Section 2** in our paper.
We also wrote a simple script to unzip and copy the necessary files from [our datasets](https://athinagroup.eng.uci.edu/projects/ovrseen/ovrseen-datasets/) into their respective folders (please see the [Our Datasets section of the README of this repository](https://github.com/UCI-Networking-Group/OVRseen#our-datasets)).

## Dependencies
Please see OVRseen's dependencies in the respective Wiki pages for each part:
- [Traffic collection](https://github.com/UCI-Networking-Group/OVRseen/wiki/Traffic-Collection#dependencies)
- [Post-processing](https://github.com/UCI-Networking-Group/OVRseen/wiki/Post-processing#dependencies)
- [Network-to-policy consistency](https://github.com/UCI-Networking-Group/OVRseen/wiki/Network-to-Policy-Consistency#dependencies)
- [Purpose extraction](https://github.com/UCI-Networking-Group/OVRseen/wiki/Purpose-Extraction#dependencies)
- [App Corpus](https://github.com/UCI-Networking-Group/OVRseen/wiki/App-Corpus#dependencies)

These dependencies have been taken care of in the provided Ubuntu 20.04.3 LTS virtual machine (VM).