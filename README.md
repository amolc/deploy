# GitHub Actions Deployment Guide

This project includes a GitHub Actions workflow to deploy files to a server via SSH. Follow these steps to set up the necessary SSH keys and GitHub Secrets.

## 1. Generate an SSH Key Pair

On your local machine or server, generate a new SSH key pair using the Ed25519 algorithm:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com" -f ./id_rsa_deploy -N ""
```

This will create two files:
- `id_rsa_deploy`: The **Private Key** (Keep this secure!)
- `id_rsa_deploy.pub`: The **Public Key**

## 2. Authorize the Public Key on the Server

Since you are running this on the server itself, you can authorize the key locally:

```bash
cat ./id_rsa_deploy.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

*This adds the generated public key to the list of keys authorized to log into this server.*

## 3. Configure GitHub Secrets

Go to your GitHub repository and navigate to:
**Settings > Secrets and variables > Actions > New repository secret**

Add the following secrets:

| Name | Description | Example |
|------|-------------|---------|
| `SERVER_IP` | Your server's public IP address or domain. | `123.45.67.89` |
| `SERVER_USER` | The SSH username for deployment. | `root` or `deploy-user` |
| `SSH_PRIVATE_KEY` | The entire content of your **Private Key** (`id_rsa_deploy`). | `-----BEGIN RSA PRIVATE KEY----- ...` |
| `SERVER_PATH` | The destination directory on your server. | `/var/www/my-project` |

## 4. How the Workflow Works

- **Trigger:** The workflow starts whenever you push to the `main` branch.
- **Copying Files:** It uses the `appleboy/scp-action` to securely copy files from the repository to your server's target path.
- **Remote Execution:** (Optional) You can add post-deployment commands in the `appleboy/ssh-action` step in `.github/workflows/deploy.yml` (e.g., `npm install`, `systemctl restart service`).

---

**Note:** Ensure your server's firewall allows SSH (Port 22) connections from GitHub Actions' IP ranges, or simply keep Port 22 open to the public if secured with key-based authentication.


Write a small note about Pm2 installation and starting it.

### Pm2 Installation and Starting

```bash
npm install -g pm2
```

### Pm2 Starting

```bash
pm2 start rundhango.sh --name dhango
```


```bash
pm2 list
```





