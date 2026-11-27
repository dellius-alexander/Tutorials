# Host your Git repositories on Synology DSM 7.2

**Outcome:** Your Mac holds the working copy where you edit and commit. Gitea holds the shared Git repository on your NAS. A push sends committed history to the NAS. A clone creates another working copy. Gitea also stores issues, account permissions and pull requests, so backing up the whole service matters.

This walkthrough is for a personal, LAN-only installation on a NAS that supports Container Manager. It uses SQLite, one container and one persistent data directory. For a single Mac, an SSH tunnel gives you an encrypted web login without buying a domain or managing certificates. Standard Git pushes and pulls use a separate SSH endpoint and work with the browser tunnel closed. The tunnel requires a DSM administrator login. For a team, use a trusted HTTPS hostname and DSM reverse proxy before inviting other users so they do not need DSM administrator credentials.

## 1. Prepare the NAS

1. In DSM open **Control Panel → Info Center**. Record the model. In **Storage Manager**, confirm the volume is healthy and has room for repositories, attachments and growth. Apply the supported DSM security updates for your model after checking your existing backup.
2. Open **Package Center**, search for **Container Manager** and install it. If it is missing, check the model on Synology's package page below. If unsupported, this container procedure requires a different host or supported NAS. Gitea includes its own Git service.
3. Give the NAS a stable LAN address. On your Alta Labs router, reserve its current address for the NAS Ethernet interface in DHCP. This guide uses **192.168.1.50** as an example. Replace it in every command and in the YAML. Confirm DSM still opens at the reserved address.
4. Use a trusted LAN. Keep router port forwarding and automatic internet exposure disabled for these services. If you use VLANs, allow your Mac to reach NAS TCP **22** (DSM SSH, or its configured port) and **2222** (Git SSH). Restrict those ports to trusted clients at the router/firewall. Keep existing DSM management access when editing firewall rules. TCP **3300** is reserved for the web tunnel on each end.
5. In **Control Panel → User & Group → User**, create a local standard user named **giteasvc**, with a generated password and no administrator membership. This is a filesystem identity. In **Control Panel → Shared Folder**, create a dedicated share called **gitea** on your chosen volume. Grant administrators and giteasvc read/write access and restrict other users. Avoid a broad explicit group deny that also applies to giteasvc. Keep this service share out of sync jobs and ordinary SMB workflows.
6. In **Control Panel → Terminal & SNMP → Terminal**, enable SSH. From **Mac Terminal**, sign in with your existing DSM administrator account. Replace NAS_ADMIN with its username. If DSM uses another SSH port, add the corresponding option, e.g. `-p 2200`, to DSM SSH commands only. Verify the NAS SSH host fingerprint through a trusted administrative channel before accepting it.

~~~sh
ssh NAS_ADMIN@192.168.1.50
~~~

In the **NAS shell**, run the following. Replace /volume1 if File Station's shared folder properties show another volume. These commands target a fresh installation.

~~~sh
id giteasvc
id -u giteasvc
id -g giteasvc
sudo mkdir -p /volume1/gitea/data
sudo chown "$(id -u giteasvc):$(id -g giteasvc)" /volume1/gitea/data
sudo chmod 700 /volume1/gitea/data
ls -ldn /volume1/gitea/data
exit
~~~

Record both numeric IDs. The directory owner and group shown by ls should match. In File Station, review effective permissions on the share and data folder, including inherited DSM ACLs. Limit access because this directory will hold the database, private repositories and server keys.

## 2. Deploy Gitea in Container Manager

1. Open **Container Manager → Project → Create**. Name the project **gitea** and choose the **gitea** shared folder as the project path. Choose **Create docker-compose.yml** and paste the YAML below.
2. Change the example UID **1030**, GID **100**, and LAN address to your values. The image line shows an exact version from Gitea's Docker documentation. Check the official releases before deployment and use a maintained stable patch tag available for your NAS architecture. Keep the standard image family for this layout.
3. Leave the Web Station portal option disabled. Finish the wizard and build/start the project. In **Container Manager → Container → gitea → Log**, check that the image starts and listens on port 3000.

~~~yaml
services:
  server:
    image: docker.gitea.com/gitea:28.4.0
    container_name: gitea
    restart: unless-stopped
    environment:
      USER_UID: "1030"
      USER_GID: "100"
      GITEA__database__DB_TYPE: sqlite3
      GITEA__server__DOMAIN: "192.168.1.50"
      GITEA__server__ROOT_URL: "http://127.0.0.1:3300/"
      GITEA__server__SSH_DOMAIN: "192.168.1.50"
      GITEA__server__SSH_PORT: "2222"
      GITEA__service__DISABLE_REGISTRATION: "true"
      GITEA__service__REQUIRE_SIGNIN_VIEW: "true"
      GITEA__actions__ENABLED: "false"
    volumes:
      - ./data:/data
    ports:
      - "127.0.0.1:3300:3000"
      - "192.168.1.50:2222:22"
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
~~~

The left side of each port mapping belongs to the NAS. The container answers web traffic on 3000 and Git SSH on 22. The relative mount places Gitea's persistent files under the project's data folder. Keep the default container bridge network and privileged mode off. On older Docker engines, loopback-published ports can be reachable by peers on the same LAN segment. Check from another LAN device that http://NAS-IP:3300 is unreachable and enforce trusted network segmentation before setup if necessary.

## 3. Open the private web interface and complete installation

In a **Mac Terminal** window, start the tunnel and leave it running. A quiet terminal after authentication is expected.

~~~sh
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:3300:127.0.0.1:3300 NAS_ADMIN@192.168.1.50
~~~

1. On that Mac open **http://127.0.0.1:3300/**. The browser connects to your Mac's loopback address and SSH carries the traffic to the NAS. Bookmark this exact URL. Reopen the tunnel each time you want the website. An SSH forwarding error is covered below.
2. In the installer choose **SQLite3**. Keep the supplied database, repository and LFS paths inside /data and the runtime username **git**. Confirm the **HTTP listen port is 3000**, the **Base URL is http://127.0.0.1:3300/** and the advertised **SSH port is 2222**. Leave email delivery disabled unless you have configured SMTP.
3. Expand **Administrator Account Settings**. Explicitly create your Gitea administrator with a unique username, email and strong password before clicking **Install Gitea**. Store the credentials in your password manager. This is a separate account from your DSM login.
4. Sign in. Under your avatar's **Settings → Security**, enroll two-factor authentication and save the recovery codes offline. In **Site Administration → User Accounts**, create a regular Gitea user for daily work, e.g. **dellius**. Sign in as that user and enable its 2FA too. The examples below assume this user owns your repositories.
5. In a second Mac terminal, run the check below with the tunnel open. Look for a healthy response. Keep the tunnel open through setup.

~~~sh
curl --fail http://127.0.0.1:3300/api/healthz
~~~

### Alternative web access through DSM HTTPS

If SSH forwarding is disabled or you want several users to browse Gitea, use DSM's reverse proxy. This route assumes you control a hostname and can obtain a matching TLS certificate trusted by your clients.

1. Create a local DNS record for your chosen name (for example, git under a domain you own) pointing to the NAS LAN IP. Verify the address on the Mac with **dscacheutil -q host -a name YOUR-GIT-HOSTNAME**.
2. Obtain a certificate for that exact name from your domain certificate provider using DNS validation, or from a private CA already trusted by the Macs. In **DSM → Control Panel → Security → Certificate → Add**, import the private key, server certificate and intermediate chain.
3. Under **Control Panel → Login Portal → Advanced → Reverse Proxy**, create a rule. Source is **HTTPS**, your exact hostname, port **443**. Destination is **HTTP**, hostname **127.0.0.1**, port **3300**. Assign the matching certificate to that hostname in **Security → Certificate → Settings**. Allow trusted LAN clients to reach TCP 443.
4. Edit the project YAML and set **GITEA__server__ROOT_URL** to **https://YOUR-GIT-HOSTNAME/**. Rebuild the project with its existing data directory. Visit that URL, verify the browser trusts the certificate and complete the same installer fields using the HTTPS base URL. If already installed, sign in and check generated links. You can now close the administrative SSH tunnel and disable DSM SSH when administration is complete. The separate Git SSH endpoint remains available.

## 4. Connect Git on your Mac

Run **git --version**. If Git is missing, run **xcode-select --install**, finish Apple's installer and reopen Terminal. Set the author information you want in future commits. Omit --global and run inside a single repository to set a project-specific identity.

~~~sh
git config --global user.name "Dellius Alexander"
git config --global user.email "YOUR-COMMIT-EMAIL"
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ls -l ~/.ssh
~~~

Choose an unused filename for this key. If id_ed25519_gitea already exists, deliberately reuse it or choose a different name throughout. Generate the key on the Mac and enter a strong passphrase. This setup requires no macOS Keychain storage.

~~~sh
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_gitea -C "MacBook to Synology Gitea"
pbcopy < ~/.ssh/id_ed25519_gitea.pub
~~~

In your **daily Gitea account → Settings → SSH / GPG Keys → Add Key**, name the key “MacBook” and paste the public key. Keep the file without the .pub suffix private. Open or create **~/.ssh/config** with a text editor. Add this block above any broad Host * defaults, using your NAS IP.

~~~sshconfig
Host gitea-nas
    HostName 192.168.1.50
    Port 2222
    User git
    IdentityFile ~/.ssh/id_ed25519_gitea
    IdentitiesOnly yes
~~~

Run **chmod 600 ~/.ssh/config**. Before connecting, check the Git server's host key independently. From the trusted **DSM administrator shell** run:

~~~sh
sudo docker exec gitea ssh-keygen -lf /data/ssh/ssh_host_ed25519_key.pub
~~~

On the **Mac**, compare the SHA256 fingerprint with the ED25519 fingerprint printed by the following connection. Accept only a match.

~~~sh
ssh -o HostKeyAlgorithms=ssh-ed25519 -T gitea-nas
~~~

Success is a Gitea greeting naming your daily user and explaining that shell access is unavailable. All Gitea clients connect as the SSH user **git**. Gitea identifies your individual account from its public key. DSM administrator SSH and Gitea SSH have distinct host keys.

## 5. Put an existing Mac repository on the NAS

1. In Gitea, sign in as the intended owner. Click **+ → New Repository**. Set owner **dellius**, name **my-project** and visibility **Private**. Leave initialization, README, license and .gitignore unchecked. Create the empty repository.
2. In Mac Terminal, change into the existing working copy. Replace the path, owner and repository name with yours. Inspect the branch and remotes before changing anything.

~~~sh
cd ~/Projects/my-project
git status
git log -1 --oneline
git branch --show-current
git remote -v
~~~

3. Confirm you are on the branch you want, with at least one commit. If the branch command prints nothing, switch to the intended named branch first. Add the NAS as a second remote named **nas**. This preserves an existing origin such as GitHub. If nas already exists, inspect it with **git remote get-url nas** before reusing it.

~~~sh
git remote add nas gitea-nas:dellius/my-project.git
git push nas HEAD
git rev-parse HEAD
git ls-remote nas "refs/heads/$(git branch --show-current)"
~~~

4. The two hashes should match. Refresh the Gitea repository page and confirm the files and commit. If you want ordinary **git pull** and **git push** on this branch to use the NAS, run **git push -u nas HEAD**. Otherwise use **git push nas HEAD** explicitly to preserve the existing upstream. On a repository with no origin you can use **origin** in place of **nas** throughout.
5. To copy all other **local** branches and tags, review **git branch -a** and **git tag**, then run **git push nas --all** and **git push nas --tags**. Remote-tracking-only branches need to be fetched and selected separately. Set the intended default branch in Gitea's repository settings. Uncommitted files, stashes, local hooks and provider issues do not travel with a branch push. If the project uses Git LFS, keep the tunnel open, install Git LFS on the Mac and transfer the LFS objects too. For a full LFS migration, fetch with **git lfs fetch --all origin** and send with **git lfs push --all nas**, then verify a fresh checkout of a tracked file. Submodules have their own remotes and access permissions.

## 6. Start a new project or clone one back

**For an existing folder of files with no Git history:** create an empty private Gitea repository as in step 5, then enter the local folder. Run **git init -b main**. Create a .gitignore suitable for the project before staging. Review env files, private keys, build outputs and any large binaries. Stage only intended files, e.g. **git add README.md src/** if those paths exist. Run **git diff --cached**, then **git commit -m "Initial commit"**. Add the remote and push using step 5.

**For a project that starts on the NAS:** create a new private repository called **lab-notes** in Gitea and select **Initialize repository with README**. Clone it to the Mac and make a round-trip change:

~~~sh
mkdir -p ~/Projects
cd ~/Projects
git clone gitea-nas:dellius/lab-notes.git
cd lab-notes
printf '\nFirst note from my MacBook.\n' >> README.md
git diff
git add README.md
git commit -m "Add first lab note"
git push
~~~

A clone automatically creates **origin** and sets branch tracking. Refresh Gitea to see your change. For subsequent sessions, start with a clean working tree and **git pull --ff-only**, edit, review **git diff**, stage, commit and push. If the histories diverge, fetch and review them before merging. To review changes before updating main, use **git switch -c feature/notes**, commit there, push with **git push -u origin feature/notes**, then open a pull request in Gitea.

**If the source files already live on a NAS share:** make a separate local copy on your Mac, including hidden files, while the source is idle. If it contains .git, verify **git status** and **git log** in the copy and follow step 5. If it is plain files, follow the new-folder procedure above. A bare repository has HEAD, objects and refs at its top level. For one of those, clone it into a working folder first, then check all branches you intend to transfer. Let Gitea create and manage its own server-side repository. Pushing through Git keeps its permissions and hooks intact.

## 7. Back up, restore and upgrade

1. Install **Hyper Backup** from Package Center. Create a **Folders and Packages** backup task, choose a different physical device, another NAS or an off-site destination, and select the entire **gitea** share. Include docker-compose.yml and the complete data directory. These contain repositories, SQLite, app.ini secrets, attachments, LFS objects and SSH host keys for this configuration. Enable backup encryption, keep the recovery key separately and enable rotation and integrity checks.
2. For the first consistent backup, stop **Container Manager → Project → gitea** and confirm the container is stopped. Run **Back up now** in Hyper Backup, wait for success, then start the project. Confirm web login and SSH work again. Coordinate this same stopped interval for recurring backups. On a compatible Btrfs system you can shorten downtime by taking a snapshot while stopped, restarting immediately and backing up that frozen snapshot through a supported snapshot workflow. A scheduled copy of the live share alone does not guarantee consistency.
3. Record the NAS volume, share path, UID/GID, port mappings and exact image version. Keep the instructions and backup recovery key accessible if the NAS fails. Export DSM settings separately if you also need to rebuild user accounts and network rules.
4. **Test a restore** on an isolated NAS or temporary isolated host. Restore the entire share with ownership and permissions, deploy the saved compose file using the original image version, and adapt the host IP binding to the test host. Use a separate tunnel to the restored instance. Verify an account login, issue, attachment and a fresh clone. Compare the restored HEAD to your recorded hash and test a push to a disposable repository. For a production restore, stop Gitea before restoring a matching full backup set.
5. **Upgrade deliberately:** read the target release's upgrade notes, take a verified cold backup, edit the image tag in the project's YAML, pull the new image and rebuild/recreate the project using the existing bind mount. Inspect startup logs and test login, clone and push. If rollback is needed after a database migration, restore the pre-upgrade data and compose file together with the old image.

## Troubleshooting by symptom

| What you see | What to check |
|---|---|
| Project fails to start | Read the project build log and container log. For a bind error, confirm the NAS owns the specified LAN IP and the host port is free. For a missing manifest, confirm release tag and CPU support. |
| Permission denied opening SQLite or app.ini | Confirm project path, data mount, numeric UID/GID and DSM effective ACLs. Correct ownership of the designated service folder. Keep other NAS shares untouched. |
| Browser connection refused | Keep the tunnel terminal open. Check container logs and that the project publishes NAS loopback 3300 to container 3000. If local port 3300 is occupied, free it or consistently update the local tunnel port and ROOT_URL. |
| SSH says administratively prohibited | DSM SSH forwarding is restricted. Have the NAS administrator enable permitted local forwarding according to your DSM SSH policy, or deploy trusted HTTPS through DSM's reverse proxy and update ROOT_URL. Keep the installer restricted to trusted clients. |
| Git asks for a password or identifies the wrong user | Check the gitea-nas alias, port 2222, the private key filename and the public key on the correct Gitea account. Use ssh -vT gitea-nas to see which key is offered. |
| Host key changed | Verify the current host fingerprint through DSM first. After confirming an intentional rebuild, remove the stale entry with ssh-keygen -R '[192.168.1.50]:2222' and compare the new fingerprint on reconnect. |
| Push rejected as non-fast-forward | Run git fetch nas and inspect git log --oneline --graph --all. Common cause: the NAS repo was initialized with a README. Preserve both histories or import into a fresh empty repository. Avoid force-pushing over existing work. |
| Clone URL opens localhost on a second computer | The chosen web address assumes a tunnel on each workstation. Use the NAS SSH clone URL with port 2222 for ordinary Git. For multiple web users, configure a shared trusted HTTPS hostname and update ROOT_URL. |

## Official references

- [Synology Container Manager compatibility](https://www.synology.com/en-us/dsm/packages/ContainerManager)
- [Synology Container Manager projects](https://kb.synology.com/en-us/DSM/help/ContainerManager/docker_project?version=7)
- [Gitea installation with Docker](https://docs.gitea.com/installation/install-with-docker/)
- [Gitea releases](https://github.com/go-gitea/gitea/releases)
- [Gitea configuration settings](https://docs.gitea.com/administration/config-cheat-sheet/)
- [Gitea reverse proxy configuration](https://docs.gitea.com/administration/reverse-proxies/)
- [Gitea backup consistency and restoration](https://docs.gitea.com/administration/backup-and-restore/)
- [Docker port publishing and loopback binding](https://docs.docker.com/engine/network/port-publishing/)
- [Pro Git: working with remotes](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)
