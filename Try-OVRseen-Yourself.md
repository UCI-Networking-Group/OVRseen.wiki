OVRseen is a system/framework with many parts. Thus, it can take too much time to run the entire OVRseen's workflow: collecting network traffic from hundreds of apps may take days/weeks. Here, we provide instructions to run and demonstrate OVRseen's workflow quickly. Performing all the below steps may take only a few hours.

## Network Traffic
The entire workflow of OVRseen's network traffic part requires a real Oculus Quest 2 device that is connected to a local machine. We have also tested the [complete traffic collection workflow](https://github.com/UCI-Networking-Group/OVRseen/wiki/Traffic-Collection) using a Quest 2 device that is connected to a local machine that is running the provided VM (**Ubuntu 20.04.3 LTS**).

### Traffic Collection
When a Quest 2 device is not available, we cannot perform the entire [traffic collection flow](https://github.com/UCI-Networking-Group/OVRseen/wiki/Traffic-Collection). On the other hand, it took our team days/weeks to collect network traffic for 140 VR apps. Thus, this would be impractical for OVRseen's quick demo.

Nevertheless, we can still run the APK repackaging part that consists of [**step 2)** of the **Setup**](https://github.com/UCI-Networking-Group/OVRseen/wiki/Traffic-Collection#setup) and [**step 10)** of the **App Experiment**](https://github.com/UCI-Networking-Group/OVRseen/wiki/Traffic-Collection#app-experiment) to get a glimpse of OVRseen's traffic collection. These two steps will only take a few minutes to perform. For convenience, we provide a sample APK from a free Oculus app to test this part (please see [**step 10)** of the **App Experiment**](https://github.com/UCI-Networking-Group/OVRseen/wiki/Traffic-Collection#app-experiment)). When running the APK repackaging without the actual Quest 2 device being connected, we will see an error message: the script repackages the app's APK and attempts to install it directly onto the device.
```
error: no devices found
adb: error: failed to get feature set: no devices found
- waiting for device -
```
Please ignore this message and press `Ctrl+C` to abort the failed installation process.

### Post-processing
The entire workflow of [OVRseen's post-processing](https://github.com/UCI-Networking-Group/OVRseen/wiki/Post-processing) can be run on our entire network traffic dataset (collected from 140 VR apps): this can take a few hours (and up to 20GB of RAM). Alternatively, one can OVRseen's post-processing on the partial dataset (e.g., we only place PCAP files from `Oculus-Paid` inside `OVRseen/network_traffic/post-processing/PCAPs`). We provide the generated files in `intermediate_outputs` in our released datasets for your reference. From this part, we can reproduce our detailed results we reported in **Sections 3.3 and 3.4** in our paper. We have also provided scripts that will reproduce **Tables 1, 2, 3** and **Figure 2** in our paper if we run OVRseen's post-processing on our entire network traffic dataset.

## Privacy Policy

### Network-to-Policy Consistency
The entire workflow of [OVRseen's network-to-policy consistency analysis](https://github.com/UCI-Networking-Group/OVRseen/wiki/Network-to-Policy-Consistency) can be run using the output from the [OVRseen's post-processing step](https://github.com/UCI-Networking-Group/OVRseen/wiki/Post-processing) or using the same file, provided for convenience, in the `intermediate_outputs` folder from our released datasets. OVRseen's network-to-policy consistency analysis should take approximately half an hour to one hour using our datasets. From this part, we can reproduce our detailed results we reported in **Section 4.1.3** in our paper. We have also provided scripts that will reproduce **Figures 4, 5, and 6** in our paper if the analysis is run on our datasets.

### Purpose Extraction
There are two parts in [OVRseen's purpose extraction](https://github.com/UCI-Networking-Group/OVRseen/wiki/Purpose-Extraction): [(1) running privacy policy analysis on Polisis website](https://github.com/UCI-Networking-Group/OVRseen/wiki/Purpose-Extraction#privacy-policy-analysis-on-polisis-website), and [(2) running the translation layer that maps data flows from PoliCheck to text segments annotated with purposes by Polisis](https://github.com/UCI-Networking-Group/OVRseen/wiki/Purpose-Extraction#extracting-purposes). For the first part, one needs a **special token** to use Polisis API on their website ([www.pribot.org](www.pribot.org)). This token can be acquired by contacting the authors, but, unfortunately, the authors mentioned that they had to discontinue their privacy policy analysis online service as of September 2021 due to some internal issue. Thus, we this first part has to be skipped. 

The [second part](https://github.com/UCI-Networking-Group/OVRseen/wiki/Purpose-Extraction#extracting-purposes) can be run for OVRseen's quick demo to reproduce our results in **Section 4.2** and **Figure 7** in our paper.
