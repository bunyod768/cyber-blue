=======this commands are for apt and you should install GPG-KEY before =========

Installing the Wazuh manager

```bash
apt-get -y install wazuh-manager
```

Installing filebeat

```bash
apt-get -y install filebeat
```

CONFIGURING FILEBEAT

Download the preconfigured Filebeat configuration file.

```bash
curl -so /etc/filebeat/filebeat.yml https://packages.wazuh.com/4.14/tpl/wazuh/filebeat/filebeat.yml
```

Edit the /etc/filebeat/filebeat.yml configuration file and replace the following value:

a.hosts: The list of Wazuh indexer nodes to connect to. You can use either IP addresses or hostnames. By default, the host is set to localhost hosts: ["127.0.0.1:9200"]. Replace your Wazuh indexer IP address accordingly.

Create a Filebeat keystore to securely store authentication credentials.

```bash
filebeat keystore create
```

Add the default username and password admin:admin to the secrets keystore.

```bash
echo admin | filebeat keystore add username --stdin --force
echo admin | filebeat keystore add password --stdin --force
```

Install the Wazuh module for Filebeat.

```bash
curl -s https://packages.wazuh.com/4.x/filebeat/wazuh-filebeat-0.5.tar.gz | tar -xvz -C /usr/share/filebeat/module
```

DEPLOYING FILEBEATS

```bash
NODE_NAME=<SERVER_NODE_NAME>
```

and

```bash
mkdir /etc/filebeat/certs
tar -xf ./wazuh-certificates.tar -C /etc/filebeat/certs/ ./$NODE_NAME.pem ./$NODE_NAME-key.pem ./root-ca.pem
mv -n /etc/filebeat/certs/$NODE_NAME.pem /etc/filebeat/certs/filebeat.pem
mv -n /etc/filebeat/certs/$NODE_NAME-key.pem /etc/filebeat/certs/filebeat-key.pem
chmod 500 /etc/filebeat/certs
chmod 400 /etc/filebeat/certs/*
chown -R root:root /etc/filebeat/certs
```

STARTING THE WAZUH SERVER MANAGER

Enable and start the Wazuh manager service.

```bash
systemctl daemon-reload
systemctl enable wazuh-manager
systemctl start wazuh-manager
```

Run the following command to verify the Wazuh manager status.

```bash
systemctl status wazuh-manager
```

STARTING THE FILEBEAT SERVICE

```bash
systemctl daemon-reload
systemctl enable filebeat
systemctl start filebeat
```

TEST

```bash
filebeat test output
```

output result must be like this for example

```bash
elasticsearch: https://127.0.0.1:9200...
  parse url... OK
  connection...
    parse host... OK
    dns lookup... OK
    addresses: 127.0.0.1
    dial up... OK
  TLS...
    security: server's certificate chain verification is enabled
    handshake... OK
    TLS version: TLSv1.3
    dial up... OK
  talk to server... OK
  version: 7.10.2
```
