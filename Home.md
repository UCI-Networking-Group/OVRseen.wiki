# OVRseen

![](https://user-images.githubusercontent.com/15645481/135160142-bbfc2fcc-9341-43c8-a98d-0869bf3ee191.png)

The above figure is the overview of OVRseen. It describes the parts of OVRseen as the following.

## Network Traffic
* [Traffic collection:](https://github.com/UCI-Networking-Group/OVRseen/wiki/Traffic-Collection) **(1)** we obtain raw data in PCAPNG and JSON.
* [Post-processing:](https://github.com/UCI-Networking-Group/OVRseen/wiki/Post-processing) **(2)** we extract data flows _<app, data type, destination>_; and **(3)** we analyze them w.r.t. data types and ATS ecosystem.

## Privacy Policy
* [Network-to-policy consistency:](https://github.com/UCI-Networking-Group/OVRseen/wiki/Network-to-Policy-Consistency) **(4)** we build VR-specific data and entity ontologies, informed both by network
traffic and privacy policy text; and **(5)** we extract collection statements _(app, data type, entity)_ from the privacy policy; **(6)** using our improved PoliCheck, we map each data flow to a collection statement, and we perform
network-to-policy consistency analysis.
* [Purpose extraction:](https://github.com/UCI-Networking-Group/OVRseen/wiki/Purpose-Extraction) **(7)** we translate the sentence containing the collection statement into a text
segment that Polisis can use to extract the data collection purpose.

The individual Wiki page explains how to run each part of OVRseen in detail. Please also visit the page [A Glance at OVRseen](https://github.com/UCI-Networking-Group/OVRseen/wiki/A-Glance-at-OVRseen) to quickly run and see OVRseen in action.