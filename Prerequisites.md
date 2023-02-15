* Latest version of Kali Linux (tested on 64 bits) - https://kali.org/get-kali/

* Latest version of Subfinder is installed, for instructions see https://github.com/projectdiscovery/subfinder

* At least 16 GB of RAM 

* 1 TB HD - XFS filesystem recommended

* Tool provides a Kubernetes scale-out feature. Use it if you want to run the scans faster. In case you want to enable the Kubernetes option:
> * Keep the kube_config file and namespace ready with you
> * After cloning the ASF code, go into the /opt/asf/ directory and update _**.kube_vars**_ file with NAMESPACE and kube_config location.
