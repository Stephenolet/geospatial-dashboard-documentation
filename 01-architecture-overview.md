# System and Architecture Overview

Version [x.y], [month year]

## 1. Purpose

This document describes how the geospatial monitoring dashboard is built: its parts, how they connect, and where to look when something needs to change. It is written for the monitoring team and for any developer who takes over maintenance. Read it with the operations runbook and the data dictionary.

## 2. What the system does

The dashboard is a web application that maps and filters survey data collected by the programme. One landing page leads to separate dashboards, for example:

| Dashboard | Data | Typical use |
| --- | --- | --- |
| Household assessment | One point per assessed household with valid GPS, with vulnerability category, eligibility and referral flags | Targeting, follow-up planning |
| Post-distribution monitoring | One point per interview, with receipt, amount, use and feedback indicators | Monitoring delivery and accountability |
| Service facilities | One point per service location, by type | Showing coverage and gaps |

All dashboards share one application, an access gate in front of every page, and tools for producing maps for reports.

## 3. Architecture

```
Browser
   |
   v
Reverse proxy (TLS)  ->  WSGI server (2 workers, bound to localhost)  ->  Web application
                                                                         |-- dashboard pages (HTML, JavaScript map library)
                                                                         |-- data endpoints (static GeoJSON and JSON files)
                                                                         |-- access gate (email or account sign-in)
                                                                         |-- map generators (PNG or PDF output)
```

The application reads map content from static GeoJSON and JSON files, not from a live database of survey records. A separate preparation script builds those files from the cleaned analysis dataset. When new data arrive, the files are regenerated and the dashboards show the change on the next page load, with no code change.

A small database may record who has accessed the dashboards (see the data protection note). It holds no survey data.

## 4. Components

| Component | File or service | Role |
| --- | --- | --- |
| Web application | `[app]/server.py` | Registers routes, serves dashboards and data files, mounts the map tools |
| Access gate | `[app]/access_gate.py` | Requires sign-in before any page or data file is served |
| Data preparation | `[app]/prepare_data.py` | Builds GeoJSON and summary JSON from the cleaned dataset; drops points with missing or poor GPS |
| WSGI server | e.g. Gunicorn | Runs the application in production |
| Reverse proxy | e.g. Nginx with a certificate manager | Handles HTTPS and forwards requests to the application |
| Process manager | e.g. a systemd unit | Starts the application at boot and restarts it on failure |
| Map generators | `[app]/scripts/` | Produce report maps in batch, on demand, or from a drawn boundary |

## 5. Routes

| Path | Serves |
| --- | --- |
| `/` | Landing menu |
| `/assessment/` | Household assessment dashboard |
| `/pdm/` | Post-distribution monitoring dashboard |
| `/data/<file>` | GeoJSON and JSON files used by the dashboards (behind the access gate) |
| `/maps/custom` | On-demand map generator |
| `/maps/boundary` | Boundary map builder |
| `/admin/access` | Summary of dashboard access, for administrators only |

## 6. Deployment footprint

| Item | Value |
| --- | --- |
| Application folder | `[app folder]` |
| Python environment | `[app folder]/venv`, dependencies pinned in `requirements.txt` |
| Service name | `[service name]` |
| Proxy configuration | `[proxy config file]` |
| Domain | `[dashboard domain]` |

## 7. Related documents

Operations runbook; data dictionary; map production guide; data protection note; change log.
