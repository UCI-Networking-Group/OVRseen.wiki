This page explains the general steps for using Polisis to extract data collection purposes from privacy policies for "Data Collection in Context" analysis in in OVRseen.

## Prerequisites

**1) Polisis API key:** Polisis is released as an online service. The authors expose HTTP API for batch processing. To access the HTTP API, you need to obtain an API key from the authors. Please check [their website](https://pribot.org/polisis) for contact information. In following steps, we assume you already get an API key

**2) HTTP server:** Polisis takes the URL to privacy policy webpage as input, crawl the webpage and run NLP models on their server. We observed that not all websites can be successfully crawled by Polisis server, and some privacy policies are not in HTML format. And some privacy policies change over time, making the results not reproducible. So we are going to copy our local HTML files of privacy policies to our server and serve them through HTTP to Polisis. You can buy a cheap VPS (e.g. Amazon EC2/Lightsail) for this.

**3)** We will continue to work on the working directory from [Network-to-policy consistency](https://github.com/UCI-Networking-Group/OVRseen/wiki/Network-to-Policy-Consistency) part. Please make sure you have run all the steps in it. Then copy the directory for use in this part.
```
$ cd OVRseen/privacy_policy/purpose_extraction/
OVRseen/privacy_policy/purpose_extraction $ cp -r ../network-to-policy_consistency/ext ./ext
```

## Serving Privacy Policies in HTML Format over Internet

**4)** Setting up the HTTP server

There are different ways to serve HTML files over Internet depending on your environment. Here we assume you have installed NGINX http server software on a Linux server, and your server has a publicly accessible IP or domain (here I use `203.0.113.113` for example).

Copy HTML privacy policies from local machine to remote server.
```
$ ssh root@203.0.113.113 mkdir /srv/ovrseen
$ scp -r ext/html_policies/ root@203.0.113.113:/srv/ovrseen/privacy-policies/
```

Here is the NGINX configuration to serve the directory over Internet.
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

Setup NGINX accordingly. You should be able to access privacy policy pages through `http://203.0.113.113/ovrseen/privacy-policies/`.

## Run Polisis

**5)** Generate a list of privacy policy URLs to be input to Polisis API.
```
OVRseen/privacy_policy/purpose_extraction $ ls ext/html_policies/ | awk 'BEGIN{ print "App.Title,Privacy.Policy" }{ gsub(/\.html$/, ""); printf("%s,http://203.0.113.113/policies/%s.html\n", $1, $1); }' > url_list.csv
```

**6)** Run `analyze_polisis.py` script to interact with Polisis API and save results to `ext/polisis`. Please replace `<API_KEY>` in the commandline with your Polisis API key.
```
OVRseen/privacy_policy/purpose_extraction $ python3 analyze_polisis.py ext/polisis/ url_list.csv <API_KEY>
```

## Merging Polisis and PoliCheck results

**7)** Use `process-polisis-analysis-json.py` script to process raw Polisis output and run PoliCheck text preprocessor and pattern extraction on Polisis segments, so we can map between Polisis segments and PoliCheck sentences in the following step.
```
OVRseen/privacy_policy/purpose_extraction $ python3 process-polisis-analysis-json.py ext
```

**8)** Run `extract-polisis-purpose.py` to map annotated purposes from Polisis back to PoliCheck results.
```
OVRseen/privacy_policy/purpose_extraction $ python3 extract-polisis-purpose.py ext
```

After this, you will get `ext/policheck_results_w_purposes_expanded.csv`. Data in Section 4.2 and Figure 7 can be derived from it.