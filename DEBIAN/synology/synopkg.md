# Synology Package Management (`synopkg`)

To manage Synology DSM packages via the command-line interface (CLI), use the built-in synopkg utility over an SSH connection. This tool lets you list, start, stop, install, update, and remove applications without opening the Package Center web UI. [1](https://zarino.co.uk/post/synology-package-start-stop/), [2](https://www.reddit.com/r/synology/comments/z4bz56/how_to_restart_smb_service_on_dsm_711_via_cli/)

1. Prerequisites: Enable SSH & Elevate Privileges

Before running package commands, you must connect to your NAS terminal as the root user.
1. Enable SSH. In DSM, go to Control Panel > Terminal & SNMP, check Enable SSH service, and click Apply.
2. Connect via terminal. Open your computer's terminal or command prompt and connect using an administrator account:

```bash
ssh `<admin_username>@<nas_ip_address>`
```

Use code with caution.
4. Switch to root. Most synopkg operations require root permissions. Run the following command and enter your admin password again: [1](https://community.synology.com/enu/forum/20/post/144853), [2](https://www.youtube.com/watch?v=SI_zFENtM_E&t=198), [3](https://www.synoforum.com/threads/cant-install-dsm-7-because-of-webalizer.12371/), [4](https://www.youtube.com/watch?v=GHWztffYs6s&t=225)

```bash
sudo -i
```

Use code with caution.

2. Inspecting Installed Packages

Package commands require the exact internal package name (which is case-sensitive and often lacks spaces).
• List all installed packages (with versions and descriptions):

```bash
synopkg list
```
Use code with caution.

• List only the exact package names (useful for scripting):

```bash
synopkg list --name
```

Use code with caution.

• Check if a specific package is running or stopped:

```bash
synopkg status <package_name>
```

Use code with caution.

(Example: synopkg status ContainerManager)

3. Controlling Package States

You can manage running services directly from the CLI. Note that in DSM 7+, 
synopkg replaced the older synoservice utility for managing application packages. [1](https://community.synology.com/enu/forum/20/post/144853)

Action	Command	Example

```bash
# Start a package
synopkg start <package_name>	synopkg start PlexMediaServer
# Stop a package
synopkg stop <package_name>	synopkg stop HyperBackup
# Restart a package
synopkg restart <package_name>	synopkg restart SMBService
# Pause a package
synopkg pause <package_name>	synopkg pause ActiveBackup
# Resume a package
synopkg resume <package_name>	synopkg resume ActiveBackup
```

4. Installing, Updating, and Uninstalling

You can manage the full lifecycle of .spk installation files or remove stubborn packages that won't uninstall from the web interface. 
[1](https://www.synoforum.com/threads/cant-install-dsm-7-because-of-webalizer.12371/), [2](https://community.synology.com/enu/forum/20/post/144853)
• Install a local .spk file:
Download the package file to a shared folder on your NAS (e.g., /volume1/downloads/), then run:

```bash
synopkg install /volume1/downloads/<filename>.spk
```
Use code with caution.
• Install directly from a URL (DSM 7+):

```bash
synopkg install_from_server <package_name>
```
Use code with caution.
• Check for available updates:

```bash
synopkg chkupgradepkg
```
Use code with caution.
• Uninstall a package:
Stop the package first, then run the uninstall command: 
[1](https://community.synology.com/enu/forum/20/post/144853), [2](https://www.synoforum.com/threads/cant-install-dsm-7-because-of-webalizer.12371/)

```bash
synopkg stop <package_name>
synopkg uninstall <package_name>
```
Use code with caution.

5. Troubleshooting & Best Practices

• View all available flags. Run synopkg --help (or just synopkg) to see every subcommand supported by your specific DSM version. [1](https://community.synology.com/enu/forum/1/post/149358), [2](https://community.synology.com/enu/forum/17/post/77374)
• Automate via Task Scheduler. If you want to schedule package restarts, use Control Panel > Task Scheduler in DSM to run synopkg restart <package_name> as root rather than editing system boot scripts manually. [1](https://zarino.co.uk/post/synology-package-start-stop/)
• Disable SSH when finished. For security, turn off the SSH service in Control Panel > Terminal & SNMP once you are done working in the CLI. [1](https://www.youtube.com/watch?v=SI_zFENtM_E&t=198), [2](https://www.youtube.com/watch?v=GHWztffYs6s&t=225)
• Web UI Reference. For standard package repairs or managing third-party repository sources, refer to the official Synology Package Center Management Guide and Package Center Installation Tutorial. [1](https://kb.synology.com/en-global/DSM/help/DSM/PkgManApp/manage?version=7), [2](https://kb.synology.com/en-nz/DSM/tutorial/How_to_install_applications_with_Package_Center)


