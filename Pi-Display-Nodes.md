# Pi Display Nodes

This guide covers the Ice & Field display-controller software on Orange Pi display nodes. The current tested Orange Pi is an **Orange Pi Zero 3** running the **Armbian Ubuntu XFCE image made specifically for Orange Pi Zero 3**.

The Pi software is separate from the Rink Displays WordPress plugin. WordPress can supply schedule pages, while each Pi keeps its own kiosk, screen assignment, local media, and recovery services.

## Node names

Every physical Pi receives a numbered hostname:

| Node | Hostname |
| --- | --- |
| Controller / first display | `ice-and-field-display-01` |
| Second display | `ice-and-field-display-02` |
| Third display | `ice-and-field-display-03` |

Continue the same pattern for additional nodes. Friendly screen names such as **Lobby 1** or **Warm Room 1** are configured separately in the display controller.

## Escape the tiny keyboard: switch to SSH

After the Pi is connected to Wi-Fi, use its attached keyboard only long enough to open a terminal and type:

```bash
hostname -I
```

Note the first IP address shown. On the Mac, open Terminal and connect to it:

```bash
ssh display@THE_IP_ADDRESS
```

Replace `display` if a different username was chosen during Armbian setup, and replace `THE_IP_ADDRESS` with the number shown by the Pi. If SSH asks whether to trust the new computer, type `yes`, then enter the Pi user's password.

Leave that Mac Terminal window open. All remaining commands in this guide can now be copied and pasted from the Mac instead of typed on the Pi's small keyboard.

## Fresh Orange Pi installation

1. Write the correct Orange Pi Zero 3 Armbian Ubuntu XFCE image to the SD card.
2. Complete the first boot, create the display user, and connect Wi-Fi.
3. Open a terminal locally or use the SSH steps above to continue comfortably from a Mac.
4. Install Git if the image does not already include it:

```bash
sudo apt update
sudo apt install -y git
```

5. Download and install the display software:

```bash
cd ~
git clone https://github.com/sarahspins/wordpress-plugins.git ice-field-display-project
cd ice-field-display-project/ice-field-display-controller
./install-armbian.sh
```

6. Before enrolling the Pi in Tailscale, give it its permanent node number:

```bash
sudo ice-field-personalize-node 03
```

Replace `03` with the correct node number. Two reboots are expected: the first begins early personalization, and the second starts the Pi with its finished identity.

7. After the Pi returns, enroll it as a new Tailscale device:

```bash
sudo tailscale up
```

Personalization deliberately clears any existing Tailscale state, so always run it **before** `tailscale up` on a fresh installation.

## Update an installed Pi

```bash
cd ~/ice-field-display-project
git pull
cd ice-field-display-controller
./install-armbian.sh
```

The installer preserves the existing controller data and screen configuration. Reboot when the installer requests it.

Do not run the personalization command during an ordinary update. It is only for assigning or replacing a node's permanent identity.

## Create a reusable SD-card image

Finish installing, testing, and updating one Orange Pi before capturing its card. Shut the Pi down cleanly:

```bash
sudo poweroff
```

Remove the SD card after the activity light stops. On a Mac, a disk-imaging application may be used to save the entire card as an image. The command-line method is also available:

```bash
diskutil list
diskutil unmountDisk /dev/diskN
sudo dd if=/dev/rdiskN of="$HOME/Desktop/ice-field-orange-pi.img" bs=4m
diskutil eject /dev/diskN
```

Replace `diskN` with the SD card identifier shown by `diskutil list`. Verify it carefully; never guess a disk number. The `if=` side must be the SD card and the `of=` side must be the image file.

macOS may show no changing output while `dd` works. Press **Control-T** to display a progress line without interrupting it.

Use Raspberry Pi Imager's **Use custom** option, or another trusted imaging application, to write the saved image to each new card.

## Personalize a cloned card

Boot only one unpersonalized clone at a time. It initially contains the source card's hostname, machine identity, SSH host keys, and Tailscale identity.

Connect to the clone over the local network and run:

```bash
sudo ice-field-personalize-node 04
```

The early-boot service will:

- Set `ice-and-field-display-04` as the hostname.
- Generate a unique Linux machine ID.
- Generate unique SSH host keys.
- Remove the copied Tailscale identity before normal startup.
- Reboot once more with the completed identity.

The next SSH connection may warn that the host fingerprint changed. That is expected after new SSH keys are generated. Remove only the old entry for that exact hostname or IP from the Mac's SSH known-hosts file.

Then enroll the clone separately:

```bash
sudo tailscale up
```

If the imaged card exposes a writable boot partition, personalization can start automatically. Create a plain-text file named `node-number` in `/boot` or `/boot/firmware`, containing only the node number. Many Armbian cards use a Linux filesystem that macOS cannot edit, so the SSH command is the dependable method.

## Optional Ice & Field branding

After the display software is working, apply the Armbian splash screen, login background, centered wallpaper, and hidden desktop panel:

```bash
cd ~/ice-field-display-project/ice-field-display-controller
./install-armbian-branding.sh
```

Reboot after the branding installer finishes.

## Controller and display access

The controller runs locally on the Pi at:

```text
http://127.0.0.1:8787/
```

It is intentionally bound to the Pi itself. To open it securely from a Mac, create an SSH tunnel:

```bash
ssh -L 8788:127.0.0.1:8787 display@ice-and-field-display-03
```

Leave that terminal open, then visit `http://127.0.0.1:8788/` on the Mac. Replace the username or hostname when appropriate.

## Useful service commands

Check the controller and kiosk agent:

```bash
systemctl --user status ice-field-display-controller.service
systemctl --user status ice-field-display-agent.service
```

Restart the screen agent when the desktop appears but the kiosk does not:

```bash
systemctl --user restart ice-field-display-agent.service
```

Watch the kiosk log:

```bash
journalctl --user -u ice-field-display-agent.service -f
```

Chromium output for each screen is retained under:

```text
~/.local/state/ice-field-display-controller/
```

## Safe recovery installation

If Chromium is crashing or locking up the desktop, update without automatically launching the kiosk:

```bash
cd ~/ice-field-display-project
git pull
cd ice-field-display-controller
./install-armbian.sh --safe
```

Test the agent once:

```bash
systemctl --user start ice-field-display-agent.service
```

After it proves stable, restore normal startup:

```bash
systemctl --user enable --now ice-field-display-agent.service
```

## Display behavior

The Orange Pi installer protects the tested 1 GB nodes from high-resolution graphics-memory failures by requesting a 1920×1080 display mode and starting the kiosk after the desktop graphics session settles. It prefers 30 Hz and falls back to another supported 1080p refresh rate when necessary.

Hardware graphics compositing and video decoding remain enabled because both local slideshows and video transitions displayed more smoothly with them enabled. Vulkan remains disabled on the tested Orange Pi configuration.

## Current synchronization status

Named channels allow multiple screens attached to the same controller to share Schedule, Pricing, Public Skating Rules, or Video for Screens content. Full controller-to-node synchronization, cached media delivery, cloud backup retrieval, node heartbeats, and rollback are the next development phase and are not yet part of the installation workflow.

