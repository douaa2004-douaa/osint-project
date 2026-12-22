# OSINT Intelligence Platform

An Open Source Intelligence (OSINT) platform designed to collect, normalize, analyze, and visualize publicly available information about digital infrastructures.

## Project Overview

The platform helps identify digital assets, discover potential exposures, analyze relationships between infrastructure components, and monitor changes in the digital attack surface.

## Main Features

- **OSINT Collection:** Gather information from different OSINT sources.
- **Asset Discovery:** Identify domains, subdomains, IP addresses, hostnames, and cloud resources.
- **Findings Management:** Store and analyze collected observations.
- **Exposure Analysis:** Identify potential digital exposures requiring verification.
- **Risk Assessment:** Evaluate potential risks using predefined assessment logic.
- **Infrastructure Graph:** Visualize relationships between discovered assets.
- **Historical Monitoring:** Compare scan results and identify changes over time.
- **Reporting:** Generate reports summarizing collected intelligence.

## Architecture

The platform follows a backend/frontend architecture:

1. **Frontend:** HTML, CSS, JavaScript, Leaflet, and vis-network.
2. **Backend:** Python and FastAPI.
3. **Database:** PostgreSQL.
4. **OSINT Sources:** Tools and services such as Amass, Shodan, SpiderFoot, VirusTotal, and theHarvester.

## Technologies

- Python
- FastAPI
- PostgreSQL
- HTML / CSS / JavaScript
- Leaflet
- vis-network
- Docker
- Git / GitHub

## Project Workflow

1. Select a target.
2. Collect publicly available information.
3. Extract and normalize collected data.
4. Identify digital assets and relationships.
5. Analyze findings and potential exposures.
6. Evaluate potential risks.
7. Visualize results and generate reports.
8. Compare historical scan results.

## Recommendations and Future Improvements

- **Data Validation:** Verify collected observations and potential exposures before classifying them as confirmed risks.
- **Data Reliability:** Cross-reference information from multiple OSINT sources.
- **Continuous Monitoring:** Perform regular scans to track changes in the digital attack surface.
- **Risk Prioritization:** Prioritize exposures according to severity, confidence, and potential impact.
- **Source Integration:** Expand integrations with tools such as Amass, Shodan, VirusTotal, and theHarvester.
- **Historical Monitoring:** Compare successive scans and investigate disappeared assets before concluding that remediation has occurred.

## Important Note

Collected findings represent observations from OSINT sources. They do not necessarily indicate confirmed vulnerabilities or exploitable security issues. Further verification is required before drawing security conclusions.

## Disclaimer

This platform is intended for educational and authorized security research purposes. Only investigate targets for which you have appropriate authorization.

## Author

Developed as an academic project in the field of IT, networks, and cybersecurity.
