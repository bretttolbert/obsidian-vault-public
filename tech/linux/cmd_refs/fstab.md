# /etc/fstab

## Reload `/etc/fstab`

```bash
# 1. Verify syntax and check for errors before mounting
sudo findmnt --verify --verbose

# 2. Tell systemd to regenerate mount units from /etc/fstab
sudo systemctl daemon-reload

# 3. Mount all unmounted entries (excluding those with 'noauto')
sudo mount -a

```
