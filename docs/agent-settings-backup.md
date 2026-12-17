---
title: Back up and restore OpCon MFT Agent settings
sidebar_label: Settings Backup and Restore
description: "Export the OpCon MFT Agent settings to a password-protected file and import them again, to protect your configuration or move it to another server."
tags:
  - Procedural
  - System Administrator
  - Agents
  - Upgrade
---

# Back up and restore OpCon MFT Agent settings

## What is it?

The Desktop Configurator exports the OpCon MFT Agent settings to a single settings file and imports them again. A settings file has the `.rsz` extension.

- Use this before an upgrade or other change to the server, so you can restore the configuration if needed
- Use this when you move an OpCon MFT Agent configuration to another server
- Use the Settings Importer instead when the settings come from a version earlier than 3.13 that is installed on the same server

The OpCon MFT Agent also backs up its configuration file automatically every day. For details, see [Configuration backups](./trouble-shooting.md#configuration-backups).

## What a settings file contains

When you export, you choose what the settings file contains:

| Option | Contents | Default |
|---|---|---|
| **Export Config** | The configuration file, `config.xml`, and the PGP keys | Selected |
| **Export Scheduler Data** | The job groups and jobs of the Scheduler Service and their job definition files. Exported only with the **Settings for all users(requires admin privileges)** option. | Cleared |
| **Export Other Files** | The other files in the configuration folder, except log files | Selected |
| **Decrypt internal passwords on export** | The passwords stored in the settings are written to the settings file in a form that another server can use. When this option is cleared, the passwords stay encrypted and can be decrypted only on the server that exported them. | Selected |

A settings file never contains the following items, whichever options you select:

- Log files, debug data, and job run logs
- The daily configuration backups in the `ConfigBackups` folder
- The `Persistent` folder, which holds runtime data of the OpCon MFT Server

When you import a settings file, any `ConfigBackups` or `Persistent` entries it holds are skipped, so an import does not replace the backups or runtime data of the server you import to.

:::caution
When **Decrypt internal passwords on export** is selected, the settings file contains the stored passwords. Enter a password in the **Password to Protect Export** field, and store the settings file in a secure location.
:::

## Export settings

To export settings for all users, run the Desktop Configurator as an administrator. Otherwise, you can export only the settings of the current user.

To export the OpCon MFT Agent settings, complete the following steps:

1. In the Windows Start menu, open the **OpConMFT 3.13** folder and select **Desktop Configurator**. The Configurator opens.
2. Select **Settings** from the tree view.
3. In the **Settings Backups** area, select the **Export Settings** button. The **Export OpConMFT Settings** window is displayed.
4. Select the **Settings for all users(requires admin privileges)** option or the **Settings for current user** option.
5. In the **Export Details** area, select or clear the export options. To include the job groups and jobs, select the **Export Scheduler Data** option.
6. In the **Password to Protect Export** field, enter a password.
7. In the **Verify Password** field, enter the password again.
8. Enter a name and location for the settings file. The default name is `OpConMFT Settings.rsz` in your `Documents` folder.
9. Select the **Save** button. The export progress is displayed, and the window closes when the settings file is created.

A file that cannot be read during the export, such as a locked file, is skipped and the export continues.

## Import settings

A settings file can be imported only into the same major and minor version that exported it, or a later one. A settings file from an earlier version is rejected with the message **Unable to import settings file from old version**. To import settings from a version earlier than 3.13, use the [Settings Importer](#import-settings-from-an-earlier-version).

To import settings for all users or from the settings file's own destinations, run the Desktop Configurator as an administrator.

To import OpCon MFT Agent settings, complete the following steps:

1. In the Windows Start menu, open the **OpConMFT 3.13** folder and select **Desktop Configurator**. The Configurator opens.
2. Select **Settings** from the tree view.
3. In the **Settings Backups** area, select the **Import Settings** button. The **Import OpConMFT Settings** window is displayed.
4. In the **Import Destination** area, select one of the following options:

    | Option | Result |
    |---|---|
    | **All Users** | The settings are imported into the system-wide configuration. Requires the Configurator to run as an administrator. |
    | **Current User** | The settings are imported into the configuration of the current user. |
    | **From Settings File** | Each configuration in the settings file is imported to the place it was exported from. Requires the Configurator to run as an administrator. |

5. In the **Password to Decrypt Settings** field, enter the password used when the settings file was exported.
6. Select the settings file.
7. Select the **Open** button. The import progress is displayed.
8. When the import is complete, the **Test imported settings?** message is displayed. Select **Yes** to test the imported settings, or **No** to skip the test.

If you select **Yes**, the **Post-Import Test** window is displayed. It tests the imported managed sites, outbound email connections, PGP keys, and TLS certificates and shows the result of each test. Select the **Finish** button to close it. If the license is not active, the imported settings are not tested.

Scheduler data in a settings file is imported only into the system-wide configuration, when you select **All Users** or **From Settings File**.

## Import settings from an earlier version

The Settings Importer imports the settings of a version earlier than 3.13 that is installed on the same server. The installer upgrades an installation of version 3.13.0 or later in place. Earlier versions install alongside the new version, and you use the Settings Importer to bring their settings across.

To import settings from an earlier version, complete the following steps:

1. In the Windows Start menu, open the **OpConMFT 3.13** folder and select **Settings Importer**. The **Import Settings** window is displayed and lists the earlier versions found under **Select Version**.
2. Select the version to import from.
3. Select the **Import** button. The settings of that version are imported.
4. Select the **Finished** button. The window closes.

If no earlier version is installed, the window shows **No Prior Versions Found.**

To import the settings of another Windows user, you may need to sign in as that user and run the Settings Importer again.

## FAQs

**Does a settings export include the job definitions?**

Only when you select the **Export Scheduler Data** option. This option is cleared by default.

**Can I import a settings file on a different server?**

Yes. Select the **Decrypt internal passwords on export** option when you export, so that the stored passwords can be used on the other server. Protect the settings file with a password.

**Are the daily configuration backups included in a settings file?**

No. The `ConfigBackups` folder is never exported, and it is skipped when a settings file is imported.

**Related topics:**

- [MFT Agent installation](./agent-installation.md)
- [Troubleshooting](./trouble-shooting.md)
- [Security](./security.md)
