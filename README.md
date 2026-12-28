# SOAR Case Analytics & Timeline for Splunk

**Download:** [soar-case-analytics-and-timeline-for-splunk_110.tgz](https://github.com/zmour/soar_case_analytics_for_splunk/releases/latest)

Version 1.1.0 - Author: Ali Zemour (ali.zemour@gmail.com)

Build the SOAR dashboards SOAR itself does not let you build: a timeline per incident (container, artifacts, notes, playbook and action runs in time order), customizable case reports, and home widgets for SOC leads. The app reads the data that the Splunk App for SOAR already sends to Splunk.

## Installation
Install from Splunkbase (or *Apps > Install app from file*) on the search head. The app works right after installation: there is nothing to configure, every page detects the data it needs.

Requires the **Splunk App for SOAR** sending SOAR data to Splunk (phantom_* indexes or soar sourcetypes).

## Pages
- **Overview**: KPIs, 3D map owners → labels → severity, open cases
- **Case timeline**: one container in time order
- **Case reports**: filterable case report
- **Guide**: how to use the app

## How to use it
1. Check that SOAR data reaches Splunk (Overview shows containers).
2. Click a node in the 3D map to filter the open cases.
3. Open *Case timeline*, paste a container ID.
4. Schedule or email *SOAR - Weekly case report*.

### Alerting
Every alert ships **disabled**. Open *Settings > Searches, reports, and alerts*, enable the ones you need and add actions:
- **Email**: built in, set the recipients.
- **Microsoft Teams**: use the built-in *Webhook* action with a Teams workflow URL.
- **ServiceNow event or incident**: install the *Splunk Add-on for ServiceNow* and add its *ServiceNow Event Integration* or *ServiceNow Incident Integration* action.

### Requirements and compatibility
Splunk Enterprise 9.2+ and Splunk Cloud Platform. The 3D hero panel needs Dashboard Studio support for custom visualizations (Splunk Cloud 10.1.2507+ / Enterprise 10.2+); on older versions only that panel stays empty.

### Support
Developer supported. Contact: ali.zemour@gmail.com

## Third-party software
three.js (MIT), see LICENSES/three.js-LICENSE.txt.

## Release notes

### 1.1.0
- New: tab bar with icons on every page.
- Fixed: the open high severity count also included closed critical cases.
- New: 3D flow map with stacked layers, icons, animated flows and incident badges (replaces the rotating graph).
- New icons.

## License

Apache-2.0. Bundled libraries keep their own license.
