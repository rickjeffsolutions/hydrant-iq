# HydrantIQ
> Every fire hydrant in your city has a story and most of them are screaming for maintenance right now

HydrantIQ is a municipal water utility platform that tracks the full lifecycle of every fire hydrant in a jurisdiction — from installation records and flow test results to GPS-anchored condition reports filed by field crews on mobile. It integrates directly with GIS layers and CAD water system maps so when a house is on fire at 2am, dispatch already knows which hydrant is pressure-certified and which one has been leaking since 2019. Public works departments have been managing this in Excel for decades and I refuse to accept that reality any longer.

## Features
- Full hydrant lifecycle tracking: installation, inspection history, valve replacements, and decommission records in one place
- Flow test result logging with automated pressure threshold alerts across more than 40 configurable failure conditions
- Live GIS layer integration so field crews see real-time hydrant status overlaid on CAD water system maps
- Mobile-first condition reporting with photo capture, GPS tagging, and offline sync for crews in dead zones
- Dispatch-ready hydrant certification dashboard — because seconds matter

## Supported Integrations
Esri ArcGIS, Cityworks, Accela, IBM Maximo, SCADA Link, HydroNet API, Salesforce Field Service, PipelineIQ, Trimble Unity, FlowPoint Pro, AWS GovCloud, PagerDuty

## Architecture
HydrantIQ is built on a microservices architecture with each domain — inspections, flow testing, dispatch integration, and GIS sync — running as an independently deployable service behind an internal API gateway. All hydrant records and inspection history are stored in MongoDB because the document model maps cleanly to the way field data actually arrives: messy, nested, and inconsistent. Redis handles the long-term audit log so the retention layer stays fast under regulatory query load. The mobile sync layer runs on a custom conflict-resolution protocol I built over six weekends and it has not dropped a single record in fourteen months of production use.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.