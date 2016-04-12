## Overview

The plugin `customsql` is a **report plugin**, extending Moodle's reporting subsystem, that provides support for "ad hoc SQL queries". 

Such SQL queries were implemented in the legacy WBLMS, and provide critical administrative reports regarding employee course completion and certifications. However, the legacy version of this plugin was not compatible with Moodle version 2.5, which is the version that is used in the WBLMS cloud instance.

Fortunately, the plugin was re-written to be compatible with Moodle v2.5 and is currently maintained in the plugin repository at [Moodle.org](https://moodle.org/plugins/mod_certificate).

## Implementation

As a _report plugin_, installation of the **customsql** module differs from the other, so-called "mod" plugins in that it's located under the `/var/www/moodle/admin/report/` directory. Complete installation instructions (and several alternative approaches) can be found in the [Moodle system documentation](https://docs.moodle.org/30/en/Installing_plugins).

The collection of unique SQL scripts that were developed specifically for use in the legacy WBLMS must be migrated into the cloud instance. We still need to determine the most expedient method for migrating those scripts, but re-keying the SQL sources into the new module is always a possibility.

## Support

Since it is considered an "active" plugin, support questions can be submitted to its page in the Plugin Repository and answers are provided by Moodle developers.