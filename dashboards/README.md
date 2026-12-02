# Dashboards

`Cisco_Syslog_Trends_Grafana_Dashboard_v2.json` is an importable dashboard export, not automatic provisioning.

In Grafana:

1. Go to **Dashboards → New → Import**.
2. Upload `Cisco_Syslog_Trends_Grafana_Dashboard_v2.json`.
3. Map its `Loki` datasource input to the provisioned Loki datasource.
4. Save the imported dashboard.

It expects Cisco records on the TCP Alloy listener and parses Cisco IOS/IOS-XE-style syslog at query time. It intentionally does not promote parsed Cisco fields into Loki labels.
