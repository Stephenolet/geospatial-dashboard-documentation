# Deployment and Operations Runbook

Version [x.y], [month year]

## 1. Purpose

Step-by-step procedures for installing, running, updating, backing up and restoring the dashboard. Commands assume a Linux server with Python 3, a reverse proxy and systemd. Replace placeholders before use.

## 2. Before you start

You need administrator access to the server, the application package, the cleaned dataset for each dashboard, a domain pointing to the server, and the access-gate settings agreed with the data protection focal point.

## 3. First installation

### 3.1 Upload and unpack

```
sudo mkdir -p [app folder]
sudo unzip dashboard-package.zip -d [app folder]
sudo chown -R [service user]: [app folder]
```

### 3.2 Python environment

```
cd [app folder]
python3 -m venv venv
venv/bin/pip install -r requirements.txt
```

### 3.3 Service

Create `/etc/systemd/system/[service name].service`:

```
[Unit]
Description=Geospatial monitoring dashboard
After=network.target

[Service]
User=[service user]
WorkingDirectory=[app folder]
ExecStart=[app folder]/venv/bin/gunicorn -w 2 -b 127.0.0.1:[port] server:app
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Then:

```
sudo systemctl daemon-reload
sudo systemctl enable --now [service name]
```

### 3.4 Reverse proxy and HTTPS

Point the proxy at `127.0.0.1:[port]`, then issue a certificate for `[dashboard domain]` with your certificate manager. Check that plain HTTP redirects to HTTPS.

## 4. Routine operations

### 4.1 Restart after a code or content change

```
sudo systemctl restart [service name]
sudo systemctl status [service name]
```

### 4.2 Refresh the data

1. Place the new cleaned dataset in `[app folder]/input/`.
2. Run `venv/bin/python prepare_data.py`.
3. Read the script's summary: records read, points mapped, points dropped for missing GPS or poor accuracy.
4. Confirm that no direct identifiers are in the new files (see the data protection note).
5. Reload a dashboard and check the totals against the analysis tables.

No restart is needed for data-only changes, because the files are read on each request.

### 4.3 Check logs

```
sudo journalctl -u [service name] --since "1 hour ago"
sudo tail -n 100 /var/log/[proxy]/error.log
```

## 5. Backup

Back up the application folder (without the virtual environment), the data files, the service and proxy configuration, and the access database. Store backups encrypted, off the server, and record the date and contents. Do not include raw survey exports.

```
tar --exclude=venv -czf dashboard-backup-$(date +%F).tar.gz [app folder] /etc/systemd/system/[service name].service [proxy config file]
```

## 6. Restore on a new server

Repeat section 3 using the backup in place of the package, restore the configuration files, then reissue the certificate.

## 7. Rollback

Before any change, copy the folder being changed to `[app folder]/rollback/[date]`. If the change fails, copy it back and restart the service. Delete rollback copies once the change has been stable for an agreed period, because they may contain older data.

## 8. Quick reference

| Task | Command |
| --- | --- |
| Restart | `sudo systemctl restart [service name]` |
| Status | `sudo systemctl status [service name]` |
| Refresh data | `venv/bin/python prepare_data.py` |
| Logs | `sudo journalctl -u [service name]` |
