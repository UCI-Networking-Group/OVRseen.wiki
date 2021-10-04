This page explains the general steps for checking network-to-policy consistency in OVRseen. Dataset releases: https://drive.google.com/drive/u/1/folders/10JJOOVoZWemGkdfDm7O8vo0w_8XNg80f

## Populating the working directory

**1)** Create a directory named `ext/` (you may use another path as well). This is the working directory for network-to-policy consistency check and purpose extraction. We will copy input files, run scripts and obtain output files here.
```
$ cd OVRseen/privacy_policy/network-to-policy_consistency
OVRseen/privacy_policy/network-to-policy_consistency $ mkdir ext/
```

**2)** Download the NLP model of PoliCheck from [here](https://drive.google.com/file/d/1yMB3TJt8oZX3-GHm9oB_eKU7oeJXfLbA/view?usp=sharing) and extract it to the working directory.
```
OVRseen/privacy_policy/network-to-policy_consistency $ tar xvf /path/to/NlpFinalModel.tar.gz -C ext/
```

**3)** Copy the ontologies, synonym lists and the domain-to-entity mapping list to `data/` folder under the working directory:
```
OVRseen/privacy_policy/network-to-policy_consistency $ mkdir -p ext/data
OVRseen/privacy_policy/network-to-policy_consistency $ cp ontology/*.{gml,yml} ext/data/
```

**4)** Download app privacy policies from **PLACEHOLDER**. Run `process_zipped_policies.py` to generate HTML files of privacy policies into `html_policies` folder under the working directory:
```
OVRseen/privacy_policy/network-to-policy_consistency $ python3 process_zipped_policies.py path/to/PrivacyPolicies/ ext/html_policies
```

**5)** Generate `policheck_flows.csv`, the input CSV file that contains network flow tuples of all apps, from **PLACEHOLDER** file obtained from the [**Post-processing**](https://github.com/UCI-Networking-Group/OVRseen/wiki/Post-processing) step.
```
OVRseen/privacy_policy/network-to-policy_consistency $ python3 preprocess_policheck_flows.py /path/to/all-merged-with-esld-engine-privacy-developer-party.csv ext/data/policheck_flows.csv
```

After above steps, the `ext/` folder should look like this:
```
ext
├── data
│   ├── data_ontology.gml    // data ontology + synonym list
│   ├── data_synonyms.yml
│   ├── domains.yml          // domain to entity mapping
│   ├── entity_ontology.gml  // entity ontology + synonym list
│   ├── entity_synonyms.yml
│   └── policheck_flows.csv
├── NlpFinalModel  // Extract the NLP model here
│   └── ...
└── html_policies  // Put privacy policy webpages here
    ├── <app.package.name>.html
    └── ...
```

## Analyzing Network-to-Policy Consistency

**6)** Run PoliCheck's HTML preprocessor to generate plain text version of privacy policies.
```
OVRseen/privacy_policy/network-to-policy_consistency $ python3 Preprocessor.py -i ext/html_policies -o ext/plaintext_policies
```

**7)** Generate an empty privacy policy for each app without privacy policies, so PoliCheck will count flows of these apps as omitted disclosures:
```
OVRseen/privacy_policy/network-to-policy_consistency $ awk -F, 'NR > 1 { print $1 }' ext/data/policheck_flows.csv | sort -u | xargs -i touch ext/plaintext_policies/{}.txt
```

**8)** Run PoliCheck's NLP pattern extraction code. This step can take tens of minutes.
```
OVRseen/privacy_policy/network-to-policy_consistency $ python3 PatternExtractionNotebook.py ext/
```

**9)** Run our first-party name extractor to resolve non-pronoun first-party entity names.
```
OVRseen/privacy_policy/network-to-policy_consistency $ python3 CollectFirstPartyNames.py ext/
```

We copy the directory here for generating results in the next section.
```
OVRseen/privacy_policy/network-to-policy_consistency $ cp -r ext/ ext2/
```

**10)** Run the code to detect references to third-party privacy policies so our modified PoliCheck will include them as a part of the app's privacy policy.
```
OVRseen/privacy_policy/network-to-policy_consistency $ python3 detect_third_party_policies.py ext/
```

**11)** Run the consistency analysis code of PoliCheck:
```
OVRseen/privacy_policy/network-to-policy_consistency $ python3 ConsistencyAnalysis.py ext/
OVRseen/privacy_policy/network-to-policy_consistency $ python3 RemoveSameSentenceContradictions.py ext/
OVRseen/privacy_policy/network-to-policy_consistency $ python3 DisclosureClassification.py ext/
```

After this step, we will get the output file `ext/policheck_results.csv`.

## Analyzing Network-to-Policy Consistency (including Oculus and Unity privacy policies by default)

To obtain results in the part _Referencing Oculus and Unity privacy policies_ in Section 4.1.3, we continue from Step **9)** above. We have copied the working directory at this step to `ext2/` for generating new results.

When generating `policheck_flows.csv` in Step **5)**, the script has already include the Oculus privacy policy for all apps and the Unity privacy policy for Unity-based apps in the `extra_policies` column in the CSV file. Step **10)** will actually overwrite the `extra_policies` column with actually referred privacy policies. So to obtain the results of the idea case we want, simply skip Step **10)** and do Step **11)**.

**11b)** Run the consistency analysis code of PoliCheck:
```
OVRseen/privacy_policy/network-to-policy_consistency $ python3 ConsistencyAnalysis.py ext2/
OVRseen/privacy_policy/network-to-policy_consistency $ python3 RemoveSameSentenceContradictions.py ext2/
OVRseen/privacy_policy/network-to-policy_consistency $ python3 DisclosureClassification.py ext2/
```

The output is in `ext2/policheck_results.csv`.

## Making Plots

**12)** To generate plots in the paper, run `make_plots.py` with two working directories.

```
OVRseen/privacy_policy/network-to-policy_consistency $ python3 make_plots.py ext/ ext2/
```

Plots are saved as PDF files inside `ext/plots/` folder.

## Dependencies
- Ubuntu packages: `python3-dev`, `build-essential`, and `fonts-dejavu`.
```
$ apt-get install python3-dev build-essential fonts-dejavu
```
Please also see `python3_venv.sh` for Python script dependencies and run the following command to activate a virtual environment (with the right dependencies) before executing any of OVRseen's Python scripts.
```
OVRseen/virtualenv $ source python3_venv.sh
```
We can invoke the `deactivate` command to deactivate the virtual environment.
