# A guide  to power management options in optimus-manager

The whole point of the Optimus technology in laptops is that your Nvidia GPU can be turned off when you are not using it, resulting in significant power savings. optimus-manager supports several ways to control the power state of the Nvidia GPU, however since v1.2 **they are all disabled by default**. The reason for this choice is that pretty much every laptop model model requires a specific method, and using the wrong one can lead to complete system lockups, weird driver issues, or unexpected reboots.

Therefore, don't be surprised if optimus-manager does not improve your battery life straight away : you must first configure it manually to use the proper power switching method, in order for the Nvidia GPU to be turned off when running in `intel` mode. Of course, if your laptop is always plugged in or don't care about battery life, you can just ignore this page and leave the default configuration untouched.

## How to configure

Before enabling power management, you should make sure that optimus-manager works correctly without it. Switch from `intel` mode to `nvidia` and back, and check that graphical applications are running on the discrete GPU in `nvidia` mode.

The power management options must be set in the configuration file. The user configuration file is located at `/etc/optimus-manager/optimus-manager.conf`. However it's also possible to submit a *TEMPORARY* configuration file by running :
```
optimus-manager --temp-config path/to/file.conf
```
This temporary configuration will only be loaded **once**, at the next startup of the optimus-manager service (which normally happens at boot). Then optimus-manager will revert to the normal user configuration. The purpose of this feature is to allow tinkering with the power management options without ending up in a state where the machine just locks up at boot.

If you do end up in such a state though, don't panic : just edit your boot options to mask the optimus-manager service (or boot to console with the `multi-user` target), then undo your changes. See the FAQ for more details.

For power management, here are 4 parameters in the config file to worry about : `switching`, `pci_power_control`, `pci_remove`, `pci_reset`. They can all be found in the `[optimus]` section of the configuration file.

Read the following sections for a few suggested configurations. If you are unsure what to do, try them out in that order. Remember that even if your laptop appears to work normally in `intel` mode, the Nvidia GPU could still be powered on ; the only way to be sure that power management works is by checking the overall power consumption or the remaining battery time ; some laptop models also have a LED that indicates if the GPU is powered on.

Once you've found a working configuration, write it down in `/etc/optimus-manager/optimus-manager.conf` so that optimus-manager can use it for every boot.

## Configuration 1 : built-in power management inside the Nvidia driver

**Note** : this configuration is only available for laptops with [Turing-generation GPU](https://en.wikipedia.org/wiki/Turing_(microarchitecture)#Products_using_Turing) + [Coffee Lake Intel CPU](https://en.wikipedia.org/wiki/Coffee_Lake#List_of_8th_generation_Coffee_Lake_processors), or above. If you are not in this case, skip to the next section.

In their 435.17 driver, Nvidia have allowed their kernel module to handle power switching by itself and completely turn off the GPU when not in use. To use this feature (assuming compatible hardware and driver version), you need to perform some manual setups steps that optimus-manager does not do on its own (yet). Check out [this guide](http://download.nvidia.com/XFree86/Linux-x86_64/435.17/README/dynamicpowermanagement.html) from Nvidia for instructions.

Once you are set up, just leave optimus-manager's own power management options disabled and switch between `hybrid` and `nvidia` modes as you need (`intel` mode is pointless in this case).

`hybrid` lets you to use your GPU on-demand and save power (see the dedicated [Wiki page](https://github.com/Askannz/optimus-manager/wiki/Nvidia-GPU-offloading-for-%22hybrid%22-mode)). This mode is also available with the other power management configurations, but is most useful here since the GPU can be completely turned off when idle.

However, you may still want to use the `nvidia` mode if you need your external video outputs.

Note that in this configuration, optimus-manager might still print the warning about using default power management options (it has no way of detecting that it's actually handled by the driver), but you can safely ignore it.


## Configuration 2 : PCI power control

```
[optimus]
switching=nouveau
pci_power_control=yes
pci_remove=no
pci_reset=no
```
This configuration loads the open-source driver "nouveau" when in `intel` mode. To be honest, I am not sure how much control nouveau has on the power management ; however, one nice advantage of loading nouveau is that the video outputs connected to your Nvidia GPU can still work in `intel` mode, and also dynamic render offloading with `DRI_PRIME` is supported (though `nouveau` generally performs too bad for this feature to be really useful).

However `nouveau` can also be really unstable on some cards, so if you encounter any issue, disable it by setting `switching=none` and let the Linux kernel handle the power management at the PCI level (that's what `pci_power_control=yes` does).

If it still does not work, also set `pci_remove=yes` so that optimus-manager can kick the Nvidia card out of the PCI bus in `intel` mode, using the kernel's sysfs interface.

## Configuration 3 : bbswitch

```
[optimus]
switching=bbswitch
pci_power_control=no
pci_remove=no
pci_reset=no
```
This configuration uses the kernel module "bbswitch" to send standard Optimus ACPI calls to the Nvidia GPU in order to turn it off and on.

A few important notes :

* bumblebee generally uses the same power switching method, so if you already know that bumblebee works for your laptop, you should try this configuration in priority .
* The bbswitch module has to be installed for your current kernel, from the package `bbswitch` (or `bbswitch-dkms` if you're using a non-stock kernel).
* This method works for a very large range of laptop models, however it's also very prone to causing complete system lockups if a program (like the display server) tries to poke the Nvidia GPU while it's off. This problem can generally be worked around by adding a certain kernel parameter to your boot loader. Different parameters work for different laptop models, so check out [this GitHub issue](https://github.com/Bumblebee-Project/Bumblebee/issues/764) where people have been reporting their findings. Check out [this Arch Wiki page](https://wiki.archlinux.org/index.php/Kernel_parameters) to learn how to add a kernel parameter.
* The value of `pci_power_control` does not matter if bbswitch is enabled.


## Configuration 4 : acpi_call

```
[optimus]
switching=acpi_call
pci_power_control=no
pci_remove=no
pci_reset=no
```
This configuration is similar to bbswitch, but uses alternative ACPI calls instead of the standard Optimus ones (it was heavily inspired by the script [turn_off_gpu.sh](https://github.com/mkottman/acpi_call/blob/master/examples/turn_off_gpu.sh) provided by the `acpi_call` package). There is no way to know in advance which ACPI string works, so the first time you use this method optimus-manager will try a lot of them at once. This will likely cause a spam of `AE_NOT_FOUND` errors in your kernel log. If a working method is found, it will be saved to a cache and re-used to avoid re-spamming ACPI calls. If for whatever reason you want to clear that cache, delete the file `/var/lib/optimus-manager/acpi_call_string.json`.

Similarly to bbswitch, you need either the `acpi_call` or `acpi_call-dkms` package to be installed. And like bbswitch, `pci_power_control` is also ignored.

Obviously, this configuration is a last recourse solution and you should definitely try the bbswitch method first. I am not responsible of anything that might happen by calling a random ACPI string on your machine.

Also, acpi_call is likely to leave the hardware in a bad state, preventing any switching back to Nvidia until the next reboot, or even causing kernel panics. This is where you should use the `pci_reset` option, as it might mitigate the issue. Try `pci_reset=function_level` first, then `pci_reset=hot_reset`. Refer to [this StackExchange answer](https://unix.stackexchange.com/a/474378/165165) to understand what those options do. Careful : they mess with the hardware directly (particulary `hot_reset`), so again, use them at your own risk.

## What if nothing works

If none of the above configurations work, try combining them with different values for `pci_remove` and `pci_reset`.

It might happen that a configuration allows you to boot directly to `intel` mode, but not to switch from `nvidia` to `intel` or the other way around. In that case, you are only left with the option to use `--set-startup` to specify the desired GPU mode, and then reboot to apply it.

Finally, if nothing can turn your Nvidia GPU off without issues, then leave optimus-manager in its default configuration and switch to `hybrid` mode whenever you don't need your Nvidia GPU. This will keep the "nvidia" module loaded and allow it to perform its own power management. This won't completely turn the GPU off (unless you can take advantage of recently added driver features, see [configuration 1](#configuration-1--built-in-power-management-inside-the-nvidia-driver)) but should hopefully allow it to clock down to a low-power state.
