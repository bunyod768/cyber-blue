# Wazuh Indexer Installation

There are two installation methods:

- **Method 1:** Using the Wazuh installation assistant (automatic)
- **Method 2:** Step-by-step installation (manual)

---

# Method 1: Installation assistant

## Initial configuration

**1. Download the Wazuh installation assistant and the configuration file.**

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
curl -sO https://packages.wazuh.com/4.14/config.yml
```

**2. Edit `./config.yml`** (you need to do this for all Wazuh server, Wazuh indexer, and Wazuh dashboard nodes).

```yaml
nodes:
  # Wazuh indexer nodes
  indexer:
    - name: node-1
      ip: "<indexer-node-ip>"
    # ...

  # Wazuh server nodes
  server:
    - name: wazuh-1
      ip: "<wazuh-manager-ip>"
    # ...

  # Wazuh dashboard nodes
  dashboard:
    - name: dashboard
      ip: "<dashboard-node-ip>"
```

**3. Run the Wazuh installation assistant with the option `--generate-config-files`** to generate the Wazuh cluster key, certificates, and passwords necessary for installation. You can find these files in `./wazuh-install-files.tar`.

```bash
bash wazuh-install.sh --generate-config-files
```

## Wazuh indexer node installation

**1. Download the Wazuh installation assistant.**

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
```

**2. Run the Wazuh installation assistant with the option `--wazuh-indexer`.** The node name must be the same one used in `config.yml` for the initial configuration, for example, `node-1`.

```bash
bash wazuh-install.sh --wazuh-indexer node-1
```

## Cluster initialization

Run the Wazuh installation assistant with option `--start-cluster` on any Wazuh indexer node to load the new certificates information and start the cluster.

```bash
bash wazuh-install.sh --start-cluster
```

## Testing the cluster installation

**1. Run the following command to get the admin password:**

```bash
tar -axf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt -O | grep -P "\'admin\'" -A 1
```

**2. Confirm that the installation is successful.** Replace `<WAZUH_INDEXER_IP_ADDRESS>` with the IP address of the Wazuh indexer and use the password from the previous command:

```bash
curl -k -u admin https://<WAZUH_INDEXER_IP_ADDRESS>:9200
```

**3. Check if the cluster is working correctly.** Replace `<WAZUH_INDEXER_IP_ADDRESS>` with the IP address of the Wazuh indexer and enter the admin password when prompted:

```bash
curl -k -u admin https://<WAZUH_INDEXER_IP_ADDRESS>:9200/_cat/nodes?v
```

## Disable Wazuh updates

```bash
sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list
apt update
```

---

# Method 2: Step-by-step installation

The installation process is divided into three stages:

1. Certificate creation
2. Wazuh indexer nodes installation
3. Cluster initialization

## 1. Certificate creation

### Generating the SSL certificates

**1. Download the `wazuh-certs-tool.sh` script and the `config.yml` configuration file.** This creates the certificates that encrypt communications between the Wazuh central components.

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-certs-tool.sh
curl -sO https://packages.wazuh.com/4.14/config.yml
```

**2. Edit `./config.yml`** and replace the node names and IP values with the corresponding names and IP addresses.

**3. Run `./wazuh-certs-tool.sh` to create the certificates.** For a multi-node cluster, these certificates need to be later deployed to all Wazuh instances in your cluster.

```bash
bash ./wazuh-certs-tool.sh -A
```

**4. Compress all the necessary files.**

```bash
tar -cvf ./wazuh-certificates.tar -C ./wazuh-certificates/ .
rm -rf ./wazuh-certificates
```

**5. Copy the `wazuh-certificates.tar` file to all the nodes**, including the Wazuh indexer, Wazuh server, and Wazuh dashboard nodes.

## 2. Wazuh indexer nodes installation

### Installing package dependencies

Install the following packages if missing:

```bash
apt-get update && apt-get install debconf adduser procps curl
```

### Adding the Wazuh repository

**1. Install the following packages if missing.**

```bash
apt-get update && apt-get install gnupg apt-transport-https curl
```

**2. Install the GPG key.**

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && chmod 644 /usr/share/keyrings/wazuh.gpg
```

**3. Add the repository.**

```bash
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | tee -a /etc/apt/sources.list.d/wazuh.list
```

**4. Update the packages information.**

```bash
apt-get update
```

### Installing the Wazuh indexer

Install the Wazuh indexer package:

```bash
apt-get -y install wazuh-indexer
```

### Configuring the Wazuh indexer

Edit `/etc/wazuh-indexer/opensearch.yml` and replace the following values:

- **`network.host`**: Sets the address of this node for both HTTP and transport traffic. The node will bind to this address and use it as its publish address. Accepts an IP address or a hostname. Use the same node address set in `config.yml` to create the SSL certificates.
- **`node.name`**: Name of the Wazuh indexer node as defined in the `config.yml` file. For example, `node-1`.

### Deploying certificates

```bash
NODE_NAME=<INDEXER_NODE_NAME>
mkdir /etc/wazuh-indexer/certs
tar -xf ./wazuh-certificates.tar -C /etc/wazuh-indexer/certs/ ./$NODE_NAME.pem ./$NODE_NAME-key.pem ./admin.pem ./admin-key.pem ./root-ca.pem
mv -n /etc/wazuh-indexer/certs/$NODE_NAME.pem /etc/wazuh-indexer/certs/indexer.pem
mv -n /etc/wazuh-indexer/certs/$NODE_NAME-key.pem /etc/wazuh-indexer/certs/indexer-key.pem
chmod 500 /etc/wazuh-indexer/certs
chmod 400 /etc/wazuh-indexer/certs/*
chown -R wazuh-indexer:wazuh-indexer /etc/wazuh-indexer/certs
```

### Starting the service

```bash
systemctl daemon-reload
systemctl enable wazuh-indexer
systemctl start wazuh-indexer
```

## 3. Cluster initialization

Run the Wazuh indexer `indexer-security-init.sh` script on any Wazuh indexer node to load the new certificates information and start the single-node or multi-node cluster.

```bash
/usr/share/wazuh-indexer/bin/indexer-security-init.sh
```

---

# Memory locking

**1. Add the line below to `/etc/wazuh-indexer/opensearch.yml`** on the Wazuh indexer to enable memory locking:

```yaml
bootstrap.memory_lock: true
```

**2. Modify the limit of system resources.** Configuring system settings depends on the operating system of the Wazuh indexer installation.

```bash
mkdir -p /etc/systemd/system/wazuh-indexer.service.d/
cat > /etc/systemd/system/wazuh-indexer.service.d/wazuh-indexer.conf << EOF
[Service]
LimitMEMLOCK=infinity
EOF
```

**3. Edit `/etc/wazuh-indexer/jvm.options`** and set the heap size:

```text
-Xms4g
-Xmx4g
```

**4. Restart the Wazuh indexer service:**

```bash
systemctl daemon-reload
systemctl restart wazuh-indexer
```

## Disable Wazuh updates

```bash
sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list
apt update
```
