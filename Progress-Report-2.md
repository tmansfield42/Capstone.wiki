# Documentation for Progress Report 2

### This page covers some of our progress we have made since beginning Spring semester

___

**1 - Designing the network scanner**

We switched our device to an Intel NUC and had to install kali linux to this machine. You can find Kali iso's on [this](https://www.kali.org/) page.

Once Kali is installed 



___ 

# Troubleshooting

- We had an issue where we couldn't actually get Kali linux to install, something with OpenWRT and our old router was causing issues and Kali couldn't install all the necessary packages and would fail on install. To solve this, we torrented kali using the official kali website's .torrent link. This caused other issues with all of the text being a garbled mess. We fixed this by:


```nano /etc/default/grub```

change: ```GRUB_CMDLINE_LINUX_DEFAULT="quiet"``` to ```GRUB_CMDLINE_LINUX_DEFAULT="quiet nomodeset"``` 

```update-grub```

