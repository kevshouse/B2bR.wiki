Welcome to the B2bR wiki!

Here's a command list organized by defense categories for your Debian-based born2beroot project (including bonus parts):

1. System Information
```bash


hostnamectl                              # Show system info (hostname, kernel, architecture)
uname -r                                 # Display kernel version
lsb_release -a                           # Show Debian version
dpkg -l | grep 'linux-image'             # List installed kernels
systemctl list-unit-files | grep enabled # Show enabled services
```
2. Partitioning & LVM
```bash


lsblk                                    # Show block devices and partitions
sudo pvs                                 # Display physical volumes
sudo vgs                                 # Show volume groups
sudo lvs                                 # List logical volumes
df -hT                                   # Show mounted filesystems
cat /etc/fstab                           # Verify automount configuration

```
3. SSH & Security
```bash


systemctl status ssh                     # Check SSH service status
ss -tulpn | grep sshd                    # Verify SSH port (default: 4242)
sudo cat /etc/ssh/sshd_config            # Show SSH configuration
sudo ufw status numbered                 # List firewall rules
sudo ufw status verbose                  # Show detailed firewall status
```
4. User & Groups
```bash


getent passwd {username}                 # Verify user existence
getent group {groupname}                 # Check group configuration
groups {username}                         # Show user's group memberships
sudo cat /etc/sudoers.d/{your_config}     # Display sudo rules
sudo chage -l {username}                  # Show password expiration policy
```
5. Monitoring & Cron
```bash


sudo crontab -l                          # Display root's cron jobs
sudo systemctl status cron               # Verify cron service
sudo tail /var/log/syslog | grep CRON     # Check cron execution logs
ps aux | grep monitoring.sh               # Verify monitoring script is running
sudo cat /path/to/monitoring.sh          # Show script contents (permissions)
```
6. Bonus Features
A. WordPress (LAMP Stack):

```bash


systemctl status apache2                 # Check Apache status ```bash
systemctl status mariadb                 # Verify MariaDB status
curl -I http://localhost                  # Check if WordPress is accessible
sudo mysql -u root -p                     # Access MariaDB to check databases
```
B. SSL Configuration:

```bash


sudo certbot certificates                 # List SSL certificates
sudo systemctl status apache2             # Ensure Apache is running with SSL
sudo cat /etc/apache2/sites-available/000-default.conf | grep -i ssl # Check SSL config
```
C. GUI (if applicable):

```bash


systemctl status lightdm                 # Check LightDM status
```
D. Network Configuration:

```bash


ss -tuln                                 # Show listening ports
sudo ufw status                          # Verify firewall status
```
E. Logs and Auditing:

```bash


sudo tail -f /var/log/auth.log           # Monitor authentication logs
sudo less /var/log/syslog                # View system logs
```
7. Final Notes
Ensure you understand each command and its output.
Practice explaining how each command relates to your project requirements.
Be prepared to discuss any additional configurations or customizations you made during the project.