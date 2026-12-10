=======finally we will install last part of the wazuh==========
INSTALLING PACKAGE DEPENDECIES
Install the following packages if missing.

```bash
apt-get update && apt-get install debhelper tar curl libcap2-bin #debhelper version 9 or later
```

ADDING THE WAZUH REPOSITORY

##### we did it before in the w-server installation

INSTALLING THE WAZUH DASHBOARD

```bash
apt-get -y install wazuh-dashboard
```

CONFIGURING THE WAZUH DASHBOARD

Edit the /etc/wazuh-dashboard/opensearch_dashboards.yml file and replace the following values:

server.host: This setting specifies the host of the Wazuh dashboard server. To allow remote users to connect, set the value to the IP address or DNS name of the Wazuh dashboard server. The value 0.0.0.0 will accept all the available IP addresses of the host.

opensearch.hosts: The URLs of the Wazuh indexer instances to use for all your queries. The Wazuh dashboard can be configured to connect to multiple Wazuh indexer nodes in the same cluster. The addresses of the nodes can be separated by commas. For example, ["https://10.0.0.2:9200", "https://10.0.0.3:9200","https://10.0.0.4:9200"]

DEPLOYING CERTIFICATES
Replace <DASHBOARD_NODE_NAME> with your Wazuh dashboard node name, the same one used in config.yml to create the certificates, and move the certificates to their corresponding location.

```bash
NODE_NAME=<DASHBOARD_NODE_NAME>
```

and

```bash
mkdir /etc/wazuh-dashboard/certs
tar -xf ./wazuh-certificates.tar -C /etc/wazuh-dashboard/certs/ ./$NODE_NAME.pem ./$NODE_NAME-key.pem ./root-ca.pem
[ ! -e /etc/wazuh-dashboard/certs/dashboard.pem ] && mv -n /etc/wazuh-dashboard/certs/$NODE_NAME.pem /etc/wazuh-dashboard/certs/dashboard.pem
[ ! -e /etc/wazuh-dashboard/certs/dashboard-key.pem ] && mv -n /etc/wazuh-dashboard/certs/$NODE_NAME-key.pem /etc/wazuh-dashboard/certs/dashboard-key.pem
chmod 500 /etc/wazuh-dashboard/certs
chmod 400 /etc/wazuh-dashboard/certs/*
chown -R wazuh-dashboard:wazuh-dashboard /etc/wazuh-dashboard/certs
```

STARTING THE WAZUH DASHBOARD SERVICE

```bash
systemctl daemon-reload
systemctl enable wazuh-dashboard
systemctl start wazuh-dashboard
```

Edit the /usr/share/wazuh-dashboard/data/wazuh/config/wazuh.yml file and replace <WAZUH_SERVER_IP_ADDRESS> with the IP address or hostname of the Wazuh server master node.

for example

```bash
hosts:
   - default:
      url: https://<WAZUH_SERVER_IP_ADDRESS>
      port: 55000
      username: wazuh-wui
      password: wazuh-wui
      run_as: true

```

Access the Wazuh web interface with your admin user credentials. This is the default administrator account for the Wazuh indexer and it allows you to access the Wazuh dashboard.

URL: https://<WAZUH_DASHBOARD_IP_ADDRESS>

Username: admin

Password: admin

SECURITY YOUR WAZUH INSTALLATION
Use the Wazuh passwords tool to change all the internal users' passwords.

```bash
/usr/share/wazuh-indexer/plugins/opensearch-security/tools/wazuh-passwords-tool.sh --api --change-all --admin-user wazuh --admin-password wazuh
```

```bash
 congratulation you are fully installed wazuh server and components on your siem server,keep going :)
```
