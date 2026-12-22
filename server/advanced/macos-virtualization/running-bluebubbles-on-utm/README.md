---
description: >-
  This tutorial will show you how to set up BlueBubbles in a macOS virtual
  machine on an Apple Silicon Mac, using UTM.
---

# Running BlueBubbles on UTM

### Contribution Notes

This guide is a contribution by Cooper Marshall (cmarsha11 on our Discord). Thanks to @JustBen for writing the Docker guide, which this guide is based on.

### Disclaimer

This guide is not for beginners. If this is your first time setting up a BlueBubbles server or working with virtual machines, it will be difficult.

This guide is provided with no guarantees or warranty. If you encounter any problems, the community may be able to help in the Discord, but we cannot guarantee that this will work for every configuration.

This guide was tested with macOS Sequoia 15.4.1 (on both the VM and the host), an Apple M2 Mac, and UTM v4.6.5. Menus may look different in newer versions.

### Goal

This guide will walk you through running the BlueBubbles Server in a macOS VM with [UTM](https://mac.getutm.app/), a free and open source app. There are a few reasons to do this even if you already have a Mac:

* You can disable SIP for the Private API in the VM, and leave it enabled on your Mac.
* You only need to grant Full Disk Access inside the VM.
* You can [isolate the VM](#optional-isolate-the-vm-with-a-vlan) from the rest of your network.

### Limitations

* Find My is [not available in a VM](https://support.apple.com/en-au/120468). FaceTime features may need [extra setup](../../../troubleshooting-guides/fix-facetime-features-for-virtual-machines.md).
* If you move the VM to another Mac, you will need to sign in to your Apple Account again.
* Apple's [macOS license](https://www.apple.com/legal/sla/) limits how many macOS VMs you can run on a Mac, and what you can use them for. Read section 2B(iii) for your macOS version to check that your use is allowed.

### Pre-requisites

* A Mac with Apple Silicon, running macOS Sequoia (15) or newer
* [UTM](https://mac.getutm.app/)
* Comfort with the macOS Terminal

{% hint style="warning" %}
The VM must be created with macOS 15 or newer. Apple Account sign-in does not work in a VM that was [upgraded from an older version](https://developer.apple.com/documentation/virtualization/using-icloud-with-macos-virtual-machines).

Avoid macOS 26.1 in the VM. It has a [known issue](https://developer.apple.com/documentation/macos-release-notes/macos-26_1-release-notes) that stops iMessage and iCloud from working in VMs, which Apple [fixed in macOS 26.2](https://developer.apple.com/documentation/macos-release-notes/macos-26_2-release-notes).
{% endhint %}

### Create the VM

1. Open UTM and select **File** > **New**, then **Virtualize**.

   ![Creating a new VM in UTM](../../../.gitbook/assets/utm-new-vm.png)

2. Under **Operating System**, select **macOS 12+**.
3. Continue without selecting an IPSW file. UTM will download the latest version of macOS that works with your Mac.
4. Choose the memory, CPU cores, and storage size. The defaults for memory and CPU work fine.
5. Name the VM and save it.
6. Start the VM and wait for macOS to install. This takes about 15 minutes, plus the download time.
7. Follow the setup prompts in the VM. Set it up as a new Mac, and sign in to the Apple Account you want to use with BlueBubbles.
8. Open **Messages** in the VM and check that you can send and receive an iMessage before continuing.

### Install the BlueBubbles Server

Inside the VM, follow the normal [installation guide](https://bluebubbles.app/install/).

To connect when you're away from home, use one of the server's built-in proxy services or one of our [proxy guides](../../byo-proxy-service-guides/README.md), rather than forwarding a port on your router.

### Optional: Enable the Private API

{% hint style="danger" %}
Do all of these steps **inside the VM**. Do not disable SIP or change any security settings on your actual Mac.
{% endhint %}

Shut down the VM and make a copy of it in UTM first, so you can go back if something goes wrong. Don't run both copies at the same time.

Then start the VM and follow the [Private API installation guide](https://docs.bluebubbles.app/private-api/installation). When you get to the part about disabling SIP, do this instead, because a VM has no power button to hold:

1. Shut down the VM.
2. In UTM, right-click the VM and select **Run Recovery**.
3. Click **Options**, then **Continue**, and enter the VM's admin password if asked.
4. In the menu bar, select **Utilities** > **Terminal**.
5. Check that this Terminal is inside the VM's window, then run:

   ```bash
   csrutil disable
   ```

6. Shut down the VM, start it normally, and continue with the Private API guide.

### Optional: Isolate the VM with a VLAN

By default, the VM can reach your Mac and the other devices on your network. If your router supports VLANs, you can put the VM on its own isolated network instead.

You will need:

* A VLAN that is already set up on your router, with firewall rules that block it from reaching your other networks
* A wired Ethernet connection that carries that VLAN to your Mac. macOS does not support VLANs over Wi-Fi

1. On your Mac, open **System Settings** > **Network**. Click the **...** menu below the list of services, and select **Manage Virtual Interfaces...**

   ![The menu in Network settings](../../../.gitbook/assets/utm-host-network.png)

2. Click **+**, then **New VLAN**. Enter a name and your VLAN's tag, and select your Ethernet connection as the interface.
3. Open the new VLAN's details in **Network** settings. Under **TCP/IP**, set **Configure IPv4** to **Off** and **Configure IPv6** to **Link-Local Only**. Otherwise, your Mac gets its own address on the VLAN, where the VM can reach it.
4. Shut down the VM, select it in UTM, and click the settings icon.

   ![The settings icon in UTM](../../../.gitbook/assets/utm-vm-settings.png)

5. Select **Network**, set **Network Mode** to **Bridged (Advanced)**, and set the interface to your new VLAN.
6. Start the VM. If your VLAN doesn't use DHCP, set a static IP address in the VM.
7. Test it: from the VM, check that you can open a website, but can't reach your Mac or your other devices.

This also stops the BlueBubbles app's **Detect Localhost Address** feature from connecting directly to the server at home. To allow that, add a firewall rule on your router with:

* **Source**: Your main local network only. Do not use "any"
* **Destination**: The VM's IP address, on the BlueBubbles Server's port only (`1234` by default)

This lets your devices connect to the server, but still stops the VM from starting connections to them.
