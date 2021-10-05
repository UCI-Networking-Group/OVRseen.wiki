This page explains the workflow of OVRseen that leverages Polisis to extract data collection purposes from privacy policies.

# Privacy Policy Analysis on Polisis Website
## Setup
Before we use OVRseen to perform privacy policy analysis using Polisis, we have to first set up the following.

- **Polisis API key:** Polisis is released as an online service. The authors expose HTTP API for batch processing. To access the HTTP API, we need to obtain an API key from the authors. Please check [their website](https://pribot.org/polisis) for contact information. The following steps we provide assume a valid API key.

- **HTTP server:** Polisis takes the URL to a privacy policy webpage as an input. It then crawls the webpage, runs NLP models on their server, and performs the analysis. We observed that not all websites can be successfully crawled by Polisis, and some privacy policies we collected were not in HTML format. In order to make Polisis work flawlessly, we recommend that one host the privacy policy HTML files on their own webserver and use this as an input to Polisis. One can purchase a cheap VPS (e.g. Amazon EC2/Lightsail) for this purpose.

### Setting Up Webserver to Host Privacy Policies

There are different ways to host HTML files on the Internet. Here, we assume two things: (1) NGINX http server software installed on a Linux server, and (2) a publicly accessible IP or domain (e.g., `203.0.113.113`).

Please copy the privacy policy HTML files from a local machine to the (remote) Linux server. These HTML files were obtained in [**step 4)** of the Setup](https://github.com/UCI-Networking-Group/OVRseen/wiki/Network-to-Policy-Consistency#setup) in [OVRseen's network-to-policy consistency analysis](https://github.com/UCI-Networking-Group/OVRseen/wiki/Network-to-Policy-Consistency).
```
$ ssh root@203.0.113.113 mkdir /srv/ovrseen
$ scp -r ext/html_policies/ root@203.0.113.113:/srv/ovrseen/privacy-policies/
```

This is a sample of the NGINX configuration to serve the directory over the Internet.
```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    location /ovrseen/ {
        alias /srv/ovrseen/;
        autoindex on;
    }
}
```
Finally, after being set up properly, we should be able to access privacy policies through `http://203.0.113.113/ovrseen/privacy-policies/`.

## Running the Analysis through Polisis API

We will re-use `ext/` we created when performing [OVRseen's network-to-policy consistency](https://github.com/UCI-Networking-Group/OVRseen/wiki/Network-to-Policy-Consistency) part after running all the steps.

**4)** Please run the following command to make a copy of `ext/` for purpose extraction.
```
OVRseen/privacy_policy/purpose_extraction $ cp -r ../network-to-policy_consistency/ext ./ext
```

**5)** Please generate a list of privacy policy URLs as inputs to Polisis API. In the following command, we also assume `203.0.113.113` as the used public IP address.
```
OVRseen/privacy_policy/purpose_extraction $ ls ext/html_policies/ | awk 'BEGIN{ print "App.Title,Privacy.Policy" }{ gsub(/\.html$/, ""); printf("%s,http://203.0.113.113/policies/%s.html\n", $1, $1); }' > url_list.csv
```

**6)** Please run the `analyze_polisis.py` script to interact with Polisis API and save the results into `ext/polisis`. Please replace `<API_KEY>` in the command line with a valid Polisis API key.
```
OVRseen/privacy_policy/purpose_extraction $ python3 analyze_polisis.py ext/polisis/ url_list.csv <API_KEY>
```

# Extracting Purposes

**7)** Use `process-polisis-analysis-json.py` script to process raw Polisis output and run PoliCheck text preprocessor and pattern extraction on Polisis segments, so we can map between Polisis segments and PoliCheck sentences in the following step.
```
OVRseen/privacy_policy/purpose_extraction $ python3 process-polisis-analysis-json.py ext
```

**8)** Run `extract-polisis-purpose.py` to map annotated purposes from Polisis back to PoliCheck results.
```
OVRseen/privacy_policy/purpose_extraction $ python3 extract-polisis-purpose.py ext
```

After this, you will get `ext/policheck_results_w_purposes_expanded.csv`. Data in Section 4.2 and Figure 7 can be derived from it.