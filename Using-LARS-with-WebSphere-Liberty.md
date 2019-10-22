How to:
### Use LARS as an on-site mirror for WebSphere Liberty features
One use case for LARS is to provide a mirror of parts of the WebSphere Liberty repository inside a firewall. Once your LARS server is up and running, it needs to be populated with features for your version of WebSphere Liberty. The simplest way to do this is:
* Download a zip of all the features for your version of WebSphere Liberty from [IBM Fix Central](https://www-945.ibm.com/support/fixcentral/swg/selectFixes?parent=ibm%7EWebSphere&product=ibm/WebSphere/WebSphere+Liberty&release=All&platform=All&function=textSearch&text=feature). Type `wlp-featurerepo` into the search box to find the relevant zip for your Liberty installation (registration required)
* Unzip to a local directory
* Upload the features to your LARS instance using [larsClient](https://github.com/WASdev/tool.lars/blob/master/doc/LARSCLIENT.md)

### Install features from LARS into a WebSphere Liberty server
You can install features into WebSphere Liberty using a number of Liberty tools. For help on configuring these tools to install features from a LARS instance, please see the relevant Knowledge Center page:
* [installUtility](https://www-01.ibm.com/support/knowledgecenter/SSD28V_8.5.5/com.ibm.websphere.wlp.core.doc/ae/t_install_assets_installUtility.html)
* [IBM Installation Manager](https://www-01.ibm.com/support/knowledgecenter/SSD28V_8.5.5/com.ibm.websphere.wlp.core.doc/ae/t_install_assets_im.html)