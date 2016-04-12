## Overview

When West Bay migrated to Google's Office Apps platform, as well as moving its email system to Gmail, we examined the possibility of using an employee's Google credentials as the authentication credentials for accessing the WBLMS. From that requirement, we identified and procured this plugin which utilizes the open standard OAuth2 protocol for sharing authentication services between/among various platforms.

## Limitations On Use In WBLMS

This plugin supports so-called "single sign on" capability by offering a new user the opportunity to establish his/her account using existing credentials from a well-known social networking platform, such as Google, Facebook, Github and a number of other sites.

However, if the user elects to use that option, the plugin proceeds to create a **new user account** in the Moodle instance, and does not attempt to determine whether there is an existing account for that user which can be updated with new credentials.

Since the plan to migrate to the cloud instance of WBLMS is based on transferring existing WBLMS user and enrollment information from the legacy LMS instance to the cloud instance, existing account information _must_ be preserved and used: otherwise, historical information for an employee will not be "connected" to new information, and unnecessary record duplication will result.