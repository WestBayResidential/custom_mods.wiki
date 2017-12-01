## Overview

The plugin `certificate` is a certified Moodle Contributor Plugin, and is sourced from the plugin repository at [Moodle.org](https://moodle.org/plugins/mod_certificate). The description there says:
> This module allows for the dynamic generation of certificates based on predefined conditions set by the instructor.

## Customizations

The **Certificate** plugin itself is configured to be drop-in ready, simply by installing the plugin's directory structure under the subdirectory at `<moodleroot>/mod/`.

```
<moodleroot> is equivalent to the directory /var/www/moodle/ on the dev2wblms host
``` 

However, we should note that there are several additional files in the installation that are unique to its use in the WBLMS.

* File: West Bay seal
  * Image of the official West Bay seal
  * Located at `<moodleroot>/mod/certificate/pix/seals/WBRS_seal.png`
* File: Signature image
  * Image of WBRS Executive Director's personal signature
  * Located at `<moodleroot>/mod/certificate/pix/signatures/GMQuinn_title.png`
  * Several other past signature files will be found in the same directory

### Other Development Notes
01-Dec-2017: Noting that this feature was added through a feature branch 'feat_downloadcert' and deployed to the production instance with that branch enabled. Today I merged the feature branch into the 'integration' branch (which is set as the default branch, rather than 'master' branch) and plan to re-deploy this repository to a production instance of the LMS that operates exclusively from the default 'integration' branch. This should allow for easier implementation of automatic deployments.
