---
title: MFT Server configuration reference
sidebar_label: MFT Server Configuration Reference
description: "Reference for the OpCon MFT Server Console settings that control the FTP and SFTP servers, server keys, server access, and user passwords."
tags:
  - Reference
  - System Administrator
  - System Configuration
---

# MFT Server configuration reference

## What is it?

The OpCon MFT Server Console holds the settings for the two servers that setup creates, **FTP Server** and **SFTP Server**, and for the access rules that apply to all server users. This page lists those settings by window and tab.

- Use this page when you need to change a listener port, connection limit, TLS option, or server key
- Use this page when you need to limit which IP addresses can connect to the server
- For the steps to start the server and define users, see [MFT Server installation](./server-installation.md)

To open the OpCon MFT Server Console, select **Server Console** in the **OpConMFT n.nn** application menu. Each window described on this page is selected from the menu on the left.

:::note
The settings of the **FTP Server** and **SFTP Server** windows can be changed only while that server is stopped. While the server runs, the fields are not available. Select the **Stop FTP** or **Stop SFTP** button before you change them.
:::

On each tab, select the **Apply** button to save your changes or the **Cancel** button to discard them. If you select another tab while changes are not saved, the console asks whether to save them.

## FTP Server window

The **FTP Server** window configures the server that accepts FTP, FTPS, HTTP, and HTTPS connections. Select the **Start FTP** button to start the server. While the server runs, the button reads **Stop FTP**.

### General Settings tab

| Setting | Description |
|---|---|
| **Listen Address:** | The network address that the server listens on. Select one of the addresses of the machine, or the entry for all addresses. |
| **FTP Port:** | The port for FTP connections. Enter `0` to disable FTP. The usual port is `21`. |
| **HTTP Port:** | The port for web file sharing over HTTP. Enter `0` to disable HTTP. The usual port is `80`. |
| **Max Connections:** | The maximum number of connections the server accepts at one time. Enter `0` for no limit. A value is required. |
| **Max User Connections:** | The maximum number of connections one user can have at one time. Enter `0` for no limit. A value is required. |
| **Idle Time-out:** | The number of seconds a connection can stay idle before the server closes it. Enter `0` for no limit. A value is required. |
| **Logon Message:** | The message that users receive when they log on. |
| **Logoff Message:** | The message that users receive when they log off. |
| **Root Folder:** | The folder that holds the server's user folders. A value is required. If no root folder is set, the field shows the `ftproot` folder in the OpCon MFT installation folder. If the folder does not exist, the console offers to create it. Changing the root folder does not change the home folders of existing users. |
| **Passive Port Range:** | The lowest and highest ports that the server uses for passive mode data connections. If no range is set, the fields show `1024` to `5000`. The highest port must be greater than the lowest port. |
| **Redirect Passive IP:** | The IP address that the server sends to users for passive mode data connections, in place of the address of this machine |

When you save, the console checks the **FTP Port:** and **HTTP Port:** values. If another program is using a port, the console reports it and disables that listener until the port is free.

### SSL/TLS Options tab

| Setting | Description |
|---|---|
| **Use TLS** | TLS is enabled for the server. When this option is selected, you must select a certificate in the **TLS Certificates and Signing Requests** list. When it is cleared, the FTPS implicit and HTTPS listeners are disabled. |
| **Support explicit TLS over FTP (FTPES)** | Users can connect on the FTP port with or without explicit TLS. This option is selected by default when you select **Use TLS**. |
| **Require explicit TLS over FTP (FTPES)** | Users that connect on the FTP port must use explicit TLS. |
| **FTPS Implicit Port (usually 990):** | The port for implicit FTPS connections. Enter `0` to disable implicit FTPS. |
| **HTTPS Port (Usually 443):** | The port for web file sharing over HTTPS. Enter `0` to disable HTTPS. |
| **High Security FIPS Mode encryption** | The server uses FIPS mode encryption for TLS connections. |
| **TLS Certificates and Signing Requests** | The server's certificates and certificate signing requests, with the **Subject / Common Name**, **Expires**, **Default**, and **Filename** columns. Select the **Create** or **Import** button to add one. Right-click a row to view, export, or delete it. For certificate fields, see [Encryption Definitions](./agent-encryption-definitions.md). |

The options other than **Use TLS** are available only when **Use TLS** is selected. When you save, the console checks the **FTPS Implicit Port (usually 990):** and **HTTPS Port (Usually 443):** values. If another program is using a port, the console reports it and sets that port to `0`.

### Advanced tab

The **Disabled Raw FTP Commands** area lists FTP commands that you can turn away. Select a command to disable it on the server. Clear it to allow it again.

The commands are **CLNT**, **CWD**, **DELE**, **FEAT**, **LIST**, **MDTM**, **MFMT**, **MKD**, **MLSD**, **MLST**, **MODE**, **NLST**, **OPTS**, **PASV**, **PBSZ**, **PORT**, **REST**, **RETR**, **SIZE**, **STOR**, **UTF8**, **XCRC**, **XMD5**, and **XSHA1**.

## SFTP Server window

The **SFTP Server** window configures the server that accepts SFTP connections. Select the **Start SFTP** button to start the server.

### General Settings tab

| Setting | Description |
|---|---|
| **Listen Address:** | The network address that the server listens on |
| **Port:** | The port for SFTP connections. A value is required. If another program is using the port, the console reports it when you save. |
| **Max Connections:** | The maximum number of connections the server accepts at one time. Enter `0` for no limit. A value is required. |
| **Max User Connections:** | The maximum number of connections one user can have at one time. Enter `0` for no limit. A value is required. |
| **Idle Time-out:** | The number of seconds a connection can stay idle before the server closes it. Enter `0` for no limit. A value is required. |
| **Logon Message:** | The message that users receive when they log on |
| **Logoff Message:** | The message that users receive when they log off |
| **Root Folder:** | The folder that holds the server's user folders. A value is required. If the folder does not exist, the console offers to create it. |

### Server Keys tab

The **Server Keys** tab sets the host keys that the SFTP server presents to connecting users. Each key type has a **Current** key name, a **Key Path Name:** field with the path of the key file, and a **KeyInfo** button that shows the key's details.

| Key type | Fields | Key sizes when created |
|---|---|---|
| RSA | **Current RSA Key:**, **RSA Key Path Name:** | `1024`, `2048`, or `4096` bits. The default is `2048`. |
| DSA | **Current DSA Key:**, **DSA Key Path Name:** | `1024`, `2048`, or `4096` bits. The default is `2048`. |
| ECDSA | **Current ECDSA Key:**, **ECDSA Key Path Name:** | `256`, `384`, or `521` bits. The default is `384`. |
| ED25519 | **Current ED25519 Key:**, **ED25519 Key Path Name:** | `256` bits |

To create a key, select the **RSA**, **DSA**, **ECDSA**, or **ED25519** button next to **Create Key:**. In the window that opens, enter the file name in the **Key File Name:** field, select the key size from the **Key Size:** options, and select the **Create** button.

At least one key path is required. Each key path you enter must point to an existing file.

When the **High Security Mode Encryption** option is selected, the server uses high security mode encryption, and the DSA key is not used: the DSA fields and button are hidden and the DSA key path is cleared when you save.

### Advance SSH tab

The **Advance SSH** tab sets the SSH algorithms that the SFTP server offers. It has a tab for each algorithm type: **Kex**, **Hostkeys**, **Ciphers**, **HMAC**, and **Compression**.

Each tab lists the methods by **MethodName**. Select the **Enabled** option of a method to offer it, or clear it to stop offering it. Select a method and then select the **UP** or **Down** button to change its order of preference. Select the **Save** button to save the algorithm settings.

## Server Access window

The **Server Access** window sets the IP address rules for all users of the server, on the **Limit Server Access** tab. Rules for a single user are set on the **IP Restriction** tab of that user's settings.

The **Permanent IPs** tab holds the IP addresses and IP masks that are always allowed or always refused:

| Setting | Description |
|---|---|
| **No Restricted Access** | Users can connect from any IP address |
| **Allow only IP addresses listed below** | Users can connect only from the listed addresses |
| **Refuse the IP addresses listed below** | Users can connect from any address except the listed ones |
| **IP Addresses** | The address list. Enter one IP address per line. Wildcards such as `129.*` are allowed. |

The **Autoban after** _n_ **failed Logins** **For** _n_ **minutes** setting bans an IP address for the number of minutes you enter, after the number of failed logons you enter.

The **Temporarily Banned IPs** tab lists each IP address that is banned, in the **Banned IP** column, and when its ban ends, in the **Expires** column.

Select the **Apply** button to save the settings.

## Users window password options

The **Users** window, on the **User Administration** tab, has password options that apply to the users of both the FTP server and the SFTP server:

| Setting | Description |
|---|---|
| **Password Complexity Requirements** | User passwords must meet the server's complexity requirements |
| **Minimum password length** | User passwords must have at least the number of characters in the **Min Password Length:** field. When you select this option, the field is set to `8`. When it is cleared, no minimum length applies. |

Select the **Save** button to save the password options. Password options for a single user are set on the **PW Mgmt** tab of that user's settings. For the user settings, see [MFT Server installation](./server-installation.md).

## Server logs

The log files of the FTP server and the SFTP server are configured in the OpCon MFT Agent web UI. See [Troubleshooting](./trouble-shooting.md).

**Related topics:**

- [MFT Server](./server-overview.md)
- [MFT Server installation](./server-installation.md)
- [Virtual Folders](./server-virtual-folders.md)
- [Server file sharing](./server-file-sharing.md)
- [Encryption Definitions](./agent-encryption-definitions.md)
- [Troubleshooting](./trouble-shooting.md)
