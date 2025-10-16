---
title: "Repository Server"
linkTitle: "Repository Server"
weight: 30
---

## Overview

The Repository Server is an access control proxy to a [Repository](../repositories). The client uses it without direct access to the Repository. The Repository Server is always connected to exactly one Repository that is used to store backups from all of its users. It controls encryption, access and the underlying Repository. It also provides an API that can be used to write custom tools to e.g. trigger or access snapshots.

By default, every user of a Kopia Repository directly connects to the underlying Storage using read-write access. If users share a Repository with read-write access, anybody with read-write access to the same repository can decrypt or delete the other user's data. The Repository Server is a proxy to allow (multiple) clients restricted access to a shared repository.

When using a Repository Server, clients connect to the Repository Server with a username and password. They don't have direct access to the Repository or the underlying Storage. The Repository Server uses access control lists (ACLs) to restrict what a user can do. By default, every user can only access their own Snapshots (in practice, see [details below](#files-and-directories)). Access can further be restricted. You can e.g. create a user that can create backups, but can't delete data.

{{< alert title="Different security properties between direct Repository access and using a Repository Server" >}}

The Repository Server owns the encryption key. All data is encrypted/decrypted by the Repository Server, not the clients! Clients have to trust the Repository Server. If it is compromised, an attacker can access and decrypt all data from all clients. 

This is different to a client that is directly connected to a repository with a remote storage, e.g. S3. In that case, the encryption is done on the client, not the remote server.
{{< /alert >}}

Some of the functionality of the Repository Server, like access control to prevent deletion of existing data, can be configured with normal [Repositories and some remote Storage](../repositories).


## Basic Configuration

To use a Repository Server, we have to
1. create a Repository
2. create users
3. start the Repository Server (with a TLS certificate)
4. configure the client

The Repository Server should be started in a location where

- all Kopia clients can connect directly to the server
- the latency between the client and the server is low
- there is sufficient bandwidth between the client and the server

### 1. Create a Repository

Read the [documentation about creating and configuring a repository](../repositories/#repositories). 

The Repository Server tries to read the configuration from `repository.json` in the directory it starts in. The configuration file can be passed to the Repository Server with `kopia server start --config-file=</path/to/repository-config-json> …`.

### 2. Create Users

Starting with Kopia v0.8, Repository Server users can be configured using the`kopia server user` commands. Each user is identified by its lowercase `username@hostname`. The hostname by default is the name of the computer the client is connecting from (without domain name suffix).

Add a user:

```shell
$ kopia server user add myuser@mylaptop
Enter new password for user myuser@mylaptop: 
Re-enter new password for verification: 

Updated user credentials will take effect in 5-10 minutes or when the server is restarted.
To refresh credentials in a running server use the command 'kopia server refresh'.
```

Other available commands:

* `kopia server user list`- lists user accounts
* `kopia server user set`- changes user password
* `kopia server user delete`- deletes user account


### 3. Start the Repository Server

You can start the Repository Server with `kopia server start ...`. The Repository Server needs a TLS certificate to start. GRPC, the communication protocol between the client depends on TLS, and the client validates the connection with a fingerprint of the certificate.

#### Autogenerate the TLS Certificate

The Repository Server can auto-generate a TLS certificate when starting:

```shell
KOPIA_PASSWORD="<password-for-the-repository>" \
KOPIA_SERVER_CONTROL_PASSWORD="<server-control-password>" \
  kopia server start \
    --tls-generate-cert \
    --tls-cert-file ~/my.cert \
    --tls-key-file ~/my.key \
    --address 0.0.0.0:51515 \
    --server-control-username control
```

This will generate TLS certificate and key files and store them in the provided paths (`~/my.cert` and `~/my.key` respectively). It will also print the certificate's SHA256 fingerprint. You need it later in the client configuration.

```shell
SERVER CERT SHA256: 48537cce585fed39fb26c639eb8ef38143592ba4b4e7677a84a31916398d40f7
```

Note: When you start the server again you need to remove `--tls-generate-cert`. Otherwise the server will fail to start.

#### Use a custom TLS Certificate

You can use a custom TLS certificate, e.g. issued by LetsEncrypt or another CA. Provide the PEM-formatted certificate and key files with `--tls-cert-file` and `--tls-key-file` when you start the server.

To get the SHA256 fingerprint of the certificate file, use:

```shell
$ openssl x509 -in ~/my.cert -noout -fingerprint -sha256 | sed 's/://g' | cut -f 2 -d =
48537CCE585FED39FB26C639EB8EF38143592BA4B4E7677A84A31916398D40F7
```

### 4. Configure the Client

Assume you want to connect as the user `myuser` on the machine with the hostname `mylaptop`. Above we gave the user `myuser@mylaptop` access. You will also use the certificate fingerprint obtained above. Connect to the repository with:

```shell
kopia repository connect server --url https://<address>:51515 \
  --server-cert-fingerprint 48537cce585fed39fb26c639eb8ef38143592ba4b4e7677a84a31916398d40f7
```

The user will be asked for the password. Once connected, the user can use `kopia snapshot` and `kopia policy` to manage backups. Other low level repository commands like `kopia repository status` do not work with a Repository Server. The user doesn't have direct access to the Repository.

You can override the username and hostname when you connect to the Repository Server:

```shell
$ kopia repo connect server --url=http://11.222.111.222:51515 --override-username=johndoe --override-hostname=my-laptop
```

## Access Control Lists (ACL)

When the user tries to access contents (snapshots, policies, users and ACLs), the Repository Server will check permissions based on rules we call ACLs (access control lists). ACLs can be configured with `kopia server acl` (new in Kopia v0.8). 

The Repository Server starts with default ACLs that can be changed. These grant all authenticated users identified by `username@hostname` the ability to:

* read and write policies for `username@hostname` and `username@hostname:/path`,
* read and write snapshots for `username@hostname:/path`,
* read `global` policy,
* read `host`-level policies for their own `hostname`,
* read and write `user`-level policies for their own `username@hostname`,
* read and write their own `user` account `username@hostname` (to be able to change their own password),
* read objects if they know their object IDs
* write new `content` to the repository

### Files and Directories

The Repository Server doesn't perform access control checks when a user accesses a file or directory by object ID. Because of de-duplication, the same stored object might belong to multiple users. Any user who knows a valid object ID can restore its contents with `kopia restore <object-id>` or `kopia show <object-id>`. 

Users who are (or previously were) in possession of a file can easily determine its object ID. However, it is unlikely to guess 128-bit or 256-bit object IDs of unknown file contents.

On the flip side, this allows easy sharing of files between users. It is enough to pass an object IDs to let another user restore the object (either a single file or an entire directory) from the repository.

### Customize ACL Rules

You are able to customize ACL rules. You can e.g. allow some users to modify `global` or `host`-level policies or see another user's snapshots.

First, you need to enable ACL mode:

```shell
$ kopia server acl enable
```

You can now list the default ACL rules. The same rules are implicitly active if you don't enable ACLs.

```shell
$ kopia server acl list
id:c95e5a13b0b0fc874e550677f5e89262 user:*@* access:APPEND target:type=content
id:633f998af93e00c715e6417cb41df0af user:*@* access:READ target:type=policy,policyType=global
id:de21ac7a55ec1d9cf939b4cb158cc85a user:*@* access:READ target:type=policy,hostname=OWN_HOST,policyType=host
id:2314795d54060ab84cdc7fcb6e6953c8 user:*@* access:FULL target:type=policy,username=OWN_USER,hostname=OWN_HOST
id:0245e5bc1eca296e775e137a9587d09e user:*@* access:FULL target:type=snapshot,hostname=OWN_HOST,username=OWN_USER
id:fb043d9e77299e182e9297d0f4601d9b user:*@* access:FULL target:type=user,username=OWN_USER@OWN_HOST
```

Each ACL rule consists of:

* `id`: A unique identifier for the rule. Unique in every repository.
* `user`: The user the rule applies to in the form of `username@hostname`. Wildcard patterns containing an asterisk (`*`) can be used in both `username` and `hostname`.
* `access`: The access level
  * `READ`: read, but not write
  * `APPEND`: read and write, but not delete
  * `FULL`: read, write and delete
* `target`: specifies the manifests the rule applies to. 

#### `target` in ACLs

The target specification consists of `key=value` pairs. Keys match manifest labels. Each target must have a `type` and (optionally) other labels that are type-specific.

Supported values for `type` are:

  * `snapshot` with optional labels `username`, `hostname` and `path`
  * `policy` with optional labels `username`, `hostname`, `path` and `policyType`. 
    * `policyType` can be one of  `global`, `user`, `host` or `path`.
  * `user` with optional label `username`
  * `acl`

Only labels specified will be matched. Values can be literals or one of the special values:

  * `OWN_USER` - the user's own `username`
  * `OWN_HOST` - the user's own `hostname`


As an example

```
id:… user:*@* access=FULL target:type=snapshot,hostname=OWN_HOST,username=OWN_USER
```

gives all users access to their own snapshots (snapshots saved for their own username and their own hostname).

While 

```
id:… user:admin@* access=FULL target:type=snapshot,hostname=OWN_HOST
```

will give the user with the username "admin" access to snapshots of all other users with the same hostname.


#### Add ACL rules

To define an ACL rule use:

```shell
$ kopia server acl add --user U --access A --target T
```

Examples:

1. Grant user `alice@wonderland` the ability to modify the global policy:

```shell
$ kopia server acl add --user alice@wonderland \
      --access FULL --target type=policy,policyType=global
```

2. Allow all users to see all snapshots in the system:

```shell
$ kopia server acl add --user "*@*" --access READ --target type=snapshot
```

3. Give `princess@tall-tower` the ability to modify that hosts' policy:

```shell
$ kopia server acl add --user "princess@tall-tower" --access FULL \
    --target type=policy,policyType=host,hostname=tall-tower
```

4. Give `admin@somehost` the ability to add new user accounts and change passwords for existing users:

```shell
$ kopia server acl add --user "admin@somehost" --access FULL --target type=user
```

5. Give `superadmin@somehost` the ability to define new ACLs:

```shell
$ kopia server acl add --user "superadmin@somehost" \
    --access FULL --target type=acl
```

#### Delete ACL rules

To delete a single ACL rule, use `kopia server acl remove` passing the identifier of the entry:

```shell
$ kopia server acl remove 77fb0a5706ddbd9848294b36aae47079
```

To delete all ACL rules and revert to default set of rules, use:

```shell
$ kopia server acl remove --all
```

Both commands default to preview mode and must be confirmed by passing `--delete` for safety.


## Reload the Configuration 

The Repository Server fetches the configuration periodically from the Repository. This delay affects changes to ACLs, adding or modifying users and discovering new snapshots or policies. To instantly update the configuration, you can restart the Repository Server or use `kopia server refresh`:

```shell
$ kopia server refresh \
  --address=https://server:port [--server-cert-fingerprint=FINGERPRINT] \
  --server-username=control \
  --server-password=PASSWORD_HERE
```

Alternatively, on Linux and macOS, you can send a `SIGHUP` signal to a running Repository Server process:

```shell
$ ps awx | grep kopia
74189 s003  U+     0:19.19 kopia server start ...

$ kill -SIGHUP 74189
```

or simply:

```
$ killall -SIGHUP kopia
```

## Deploy a Repository Server

### Start with systemd

To run a Repository Server you should add a dedicated user. For this example we assume you

* added a user "kopia" who is in the group "kopia"
* with the home directoy "/home/kopia"
* prepared the Repository, users and certificate as described in [Basic Configuration](#basic-configuration)
  * with the Repository config file in the default location "/home/kopia/.config/kopia/repository.config" and
  * the TLS certificate files in "/home/kopia/my.cert" and "/home/kopia/my.key"

As root, create a systemd service unit file in `/etc/systemd/system/`, e.g. `/etc/systemd/system/kopia-repository-server.service`:

```ini
[Unit]
Description=Kopia Repository Server
After=syslog.target
After=network.target

[Service]
User=kopia
Group=kopia
Type=service
WorkingDirectory=/home/kopia/
Environment="HOME=/home/kopia"
Environment="KOPIA_PASSWORD=SECRET"
ExecStart=/usr/bin/kopia server start --tls-cert-file /home/kopia/my.cert --tls-key-file /home/kopia/my.key --address 0.0.0.0:51515

[Install]
WantedBy=multi-user.target
```

Reload the config and start the Repository Server service:

```shell
root@host:/etc/systemd/system# systemctl daemon-reload
root@host:/etc/systemd/system# systemctl enable --how kopia-repository-server.service 
root@host:/etc/systemd/system# systemctl status kopia-repository-server.service
● kopia-repository-server.service - Kopia Repository Server
     Loaded: loaded (/etc/systemd/system/kopia-repository-server.service; static)
     Active: active (running) since Wed 2025-10-15 22:24:39 UTC; 5s ago
   Main PID: 1331488 (kopia)
      Tasks: 8 (limit: 9302)
     Memory: 72.5M (peak: 72.8M)
        CPU: 424ms
     CGroup: /system.slice/kopia-repository-server.service
             └─1331488 /usr/bin/kopia server start --tls-cert-file /home/kopia/my.cert --tls-key-file /home/kopia/my.key --address 0.0.0.0:51515

Oct 15 22:24:39 io systemd[1]: Started kopia-repository-server.service - Kopia Repository Server.
Oct 15 22:24:39 io kopia[1331488]: Server will allow connections from users whose accounts are stored in the repository.
Oct 15 22:24:39 io kopia[1331488]: User accounts can be added using 'kopia server user add'.
Oct 15 22:24:39 io kopia[1331488]: SERVER ADDRESS: https://[::]:51515
Oct 15 22:24:39 io kopia[1331488]: Open the address above in a web browser to use the UI.
```

### Reverse Proxy

A Repository Server can be run behind a reverse proxy. The proxy has to support HTTP2 and GRPC. Here is a working example for nginx:

```nginx
server {
  listen 443 ssl http2;
  server_name mydomain.com;

  ssl_certificate_key /path/to/your/key.key;
  ssl_certificate /path/to/your/cert.crt;

  client_max_body_size 0;  # Allow unlimited upload size

  location / {
   grpc_pass grpcs://localhost:51515; # Adapt if your kopia is running on another server
  }
}
```

Make sure to use nginx>=1.16 and start your Repository Server with a certificate. Starting the Repository Server with `--insecure` does not work, as GRPC needs TLS. You can now connect to your Repository Server with your domain: `mydomain.com:443`.


### Reverse Proxy with a Unix Socket

Alternatively here is a nginx configuration using unix domain sockets:

```nginx

upstream socket {
  server unix:///tmp/kopia.sock;
}

server {
  listen 443 ssl http2;
  server_name mydomain.com;

  ssl_certificate_key /path/to/your/key.key;
  ssl_certificate /path/to/your/cert.crt;

  client_max_body_size 0;  # Allow unlimited upload size

  location / {
   grpc_pass grpcs://socket; # Adapt if your kopia is running on another server
  }
}
```

```shell
kopia server start --address unix:/tmp/kopia.sock  --tls-cert-file ~/my.cert --tls-key-file ~/my.key
```

### Socket Activaton with systemd.

The Repository Server can be run as a socket-activated systemd service. Systemd socket activation can be used for network ports (useful for non root services with a port <1024) or unix domain sockets. For the Repository Server it can be used to control the permissions of the unix domain socket when running behind a reverse proxy. Systemd will create the unix domain socket and pass it as a file descriptor in the environment to the service requireing on the socket. The Repository Server will recognize the passed in socket file descriptor and ignore the --address` parameter, if given.

It is generally desirable to configure both the socket and the service to start immediately, not on-demand so that the service starts immediately instead of on-demand (so that the maintenance can run).

An example .socket file (in this example `/etc/systemd/system/kopia-repository-server.socket`) may look like:

```ini
[Unit]
Description=Kopia

[Socket]
ListenStream=%t/kopia.sock
SocketMode=0666

[Install]
WantedBy=sockets.target
```

The service will use `Requires=` to get the socket from systemd. `/etc/systemd/system/kopia-repository-server.service`:

```ini
[Unit]
Description=Kopia Repository Server
Requires=kopia-repository-server.socket
After=syslog.target
After=network.target

[Service]
User=kopia
Group=kopia
Type=service
WorkingDirectory=/home/kopia/
Environment="HOME=/home/kopia"
Environment="KOPIA_PASSWORD=SECRET"
ExecStart=/usr/bin/kopia server start --tls-cert-file /home/kopia/my.cert --tls-key-file /home/kopia/my.key

[Install]
WantedBy=multi-user.target
```

Finally we enable and start the socket and service:

```shell
$ systemctl enable --now kopia-repository-server.socket
$ systemctl enable --now kopia-repository-server.service
$ systemctl status kopia-repository-server.service

● kopia-repository-server.service - Kopia Repository Server
     Loaded: loaded (/etc/systemd/system/kopia-repository-server.service; enabled; preset: enabled)
     Active: active (running) since Thu 2025-10-16 10:07:49 UTC; 2s ago
TriggeredBy: ● kopia-repository-server.socket
   Main PID: 13991 (kopia)
      Tasks: 8 (limit: 9302)
     Memory: 101.3M (peak: 101.8M)
        CPU: 493ms
     CGroup: /system.slice/kopia-repository-server.service
             └─13991 /usr/bin/kopia server start --tls-cert-file /home/kopia/my.cert --tls-key-file /home/kopia/my.key

Oct 16 10:07:49 io systemd[1]: Started kopia-repository-server.service - Kopia Repository Server.
Oct 16 10:07:49 io kopia[13991]: Server will allow connections from users whose accounts are stored in the repository.
Oct 16 10:07:49 io kopia[13991]: User accounts can be added using 'kopia server user add'.
Oct 16 10:07:50 io kopia[13991]: SERVER ADDRESS: unix+https:///run/kopia.sock
Oct 16 10:07:50 io kopia[13991]: Open the address above in a web browser to use the UI.
```

In the log you can see the Repository Server use `/run/kopia.sock` we created with systemd.

### Docker

See the [install instructions with Docker](../installation/#docker-images) for a docker compose example that starts the Repository Server.

## Kopia v0.8 usage notes

### Allowed Users

Prior to Kopia v0.8, the user list must be put in a text file formatted using the [htpasswd](https://httpd.apache.org/docs/2.4/programs/htpasswd.html) utility from Apache. This method is still supported in v0.8, but its recommended to use `kopia server user` to manage users instead.

To create password file for two users: 

```shell
$ htpasswd -c password.txt user1@host1
New password: 
Re-type new password: 
Adding password for user user1@host1

$ htpasswd password.txt user2@host1
New password: 
Re-type new password: 
Adding password for user user2@host1
```

### Auto-Generated TLS Certificate

Prior to Kopia v0.8, the command line for `kopia server start` also needs `--htpasswd-file ~/password.txt`

### Server Access Control (ACL)

Prior to Kopia v0.8, the rules were non-configurable and each user could only read and write their own
snapshot manifests.
