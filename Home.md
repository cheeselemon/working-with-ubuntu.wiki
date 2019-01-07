Welcome to the working-with-ubuntu wiki!

# Environments

## Setting time to right now in Ubuntu.

This will be useful when you're using a virtualbox machine such as vagrant. If you let the machine sleep and then bring it back up, your system date could be messed up. Use this to renew the date value to "now"

```sudo date -s "$(wget -qSO- --max-redirect=0 google.com 2>&1 | grep Date: | cut -d' ' -f5-8)Z"```