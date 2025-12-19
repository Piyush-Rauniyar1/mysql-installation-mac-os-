# Install and configure MySQL on macOS

This document contains copy-paste ready commands to install, manage, and secure MySQL on macOS. It includes:
- Installing Homebrew (if needed) and installing MySQL with Homebrew (recommended).
- An alternative installation path using the official MySQL installer from Oracle (downloaded from dev.mysql.com).
- Commands to start/stop services, secure the installation, and connect.
- Troubleshooting tips, a video walkthrough link, and credits.

Prerequisites
- macOS (Intel or Apple Silicon).
- A user account with permission to run Homebrew, manage LaunchAgents, or run installers.
- Terminal (zsh or bash).

--------------------------------------------------------------------
1) Install Homebrew (if you don't have it)
--------------------------------------------------------------------
Run the official Homebrew installer:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Add Homebrew to your PATH for the current shell (copy the appropriate command):

- Apple Silicon (default prefix /opt/homebrew):
```bash
eval "$(/opt/homebrew/bin/brew shellenv)"
```

- Intel macOS (default prefix /usr/local):
```bash
eval "$(/usr/local/bin/brew shellenv)"
```

Verify Homebrew:
```bash
brew --version
```

--------------------------------------------------------------------
2) Install MySQL with Homebrew (recommended)
--------------------------------------------------------------------
Install MySQL:
```bash
brew install mysql
```

Reinstall MySQL (if you already have it and want to reinstall):
```bash
brew reinstall mysql
```

Get formula information (optional):
```bash
brew info mysql
```

Start MySQL as a background service (current user):
```bash
brew services start mysql
```

Restart the service:
```bash
brew services restart mysql
```

Stop the service:
```bash
brew services stop mysql
```

List Homebrew services:
```bash
brew services list
```

Connect to MySQL (no password initially):
```bash
mysql -u root
```

Connect to MySQL (with password):
```bash
mysql -u root -p
```

Secure the installation (recommended):
```bash
mysql_secure_installation
```

Run MySQL manually (if you do not want a background service):
```bash
/opt/homebrew/opt/mysql/bin/mysqld_safe --datadir=/opt/homebrew/var/mysql
```

Verify version:
```bash
mysql --version
```

--------------------------------------------------------------------
3) Alternative: Install MySQL using Oracle (download from dev.mysql.com)
--------------------------------------------------------------------
Use this path if you prefer the official Oracle MySQL installer (PKG/DMG). This installs MySQL to /usr/local/mysql by default and is independent of Homebrew.

Download page:
- https://dev.mysql.com/downloads/mysql/

Steps (copy-paste ready):

1. Download the macOS DMG / PKG for your macOS version from the page linked above. After download, open the DMG and run the installer (.pkg) or use the `installer` command:

```bash
# Example: install a downloaded .pkg (replace with your actual pkg filename and path)
sudo installer -pkg ~/Downloads/mysql-*.pkg -target /
```

2. Start MySQL (Oracle installer provides `mysql.server` script):

```bash
# Start
sudo /usr/local/mysql/support-files/mysql.server start

# Stop
sudo /usr/local/mysql/support-files/mysql.server stop

# Restart
sudo /usr/local/mysql/support-files/mysql.server restart
```

3. Add MySQL client tools to your PATH (so `mysql` and other tools are available in terminal). Add one of these lines to your shell rc (e.g. `~/.zshrc` or `~/.bash_profile`) and then reload the shell:

```bash
# Add to PATH for the current user (append to ~/.zshrc or ~/.bash_profile)
echo 'export PATH="/usr/local/mysql/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

4. Secure and connect:

```bash
# Secure installation (set root password and other options)
sudo /usr/local/mysql/bin/mysql_secure_installation

# Connect as root (after securing)
mysql -u root -p
```

5. Verify version:
```bash
/usr/local/mysql/bin/mysql --version
# or if PATH is set
mysql --version
```

Notes for the Oracle installer path:
- The Oracle installer typically places binaries at `/usr/local/mysql` and may create a preference pane for System Preferences to start/stop the server.
- If you installed via Homebrew previously, uninstall or stop the Homebrew service before using the Oracle installer to avoid port/service conflicts:
```bash
# If Homebrew MySQL is installed and running, stop it first:
brew services stop mysql
```

--------------------------------------------------------------------
4) Common post-install tasks & tips
--------------------------------------------------------------------
- If MySQL was installed without a root password (common for Homebrew), run:
```bash
mysql_secure_installation
```

- If MySQL is configured to allow only localhost connections, that's the default for security.

- If upgrading across major versions, follow any caveats shown by `brew install` or the Oracle installer — intermediate upgrade steps may be required.

- Possible conflicts: `mysql` can conflict with `mariadb` or `percona-server` because they install similar binaries. Remove or stop conflicting services before installing another server.

- Restart MySQL after upgrades:
```bash
brew services restart mysql      # Homebrew
# or
sudo /usr/local/mysql/support-files/mysql.server restart   # Oracle installer
```

--------------------------------------------------------------------
5) Troubleshooting & debugging
--------------------------------------------------------------------
Check Homebrew configuration and recommended fixes:
```bash
brew config
brew doctor
```

Verbose / debug output during a Homebrew install:
```bash
brew install --verbose --debug mysql
```

If the `mysql` command is not found after Oracle installation, ensure `/usr/local/mysql/bin` is in your PATH (see step 3).

--------------------------------------------------------------------
6) Video help (optional)
--------------------------------------------------------------------
If you prefer a video walkthrough, watch:
- https://youtu.be/1K4m6m5y9Oo?si=ib3UJHk87Ur0WFOL

--------------------------------------------------------------------
7) Credits
--------------------------------------------------------------------
- Video walkthrough: Database Star — credit to Database Star (YouTube) for the linked video.
- This document: prepared as a concise, copy-paste command reference.

--------------------------------------------------------------------
8) Further help
--------------------------------------------------------------------
Homebrew built-in help:
```bash
brew help
brew help commands
```

Official Homebrew documentation:
- https://docs.brew.sh

MySQL (Oracle) downloads and docs:
- https://dev.mysql.com/downloads/
- https://dev.mysql.com/doc/
