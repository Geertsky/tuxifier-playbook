# tuxifier-playbook
This repository can be used to demonstrate the tuxifier collection for bare-metal installation of servers

Documentation:
* For a broad overview of Tuxifier, see [introduction](docs/introduction.md).
* For the architecture of Tuxifier, see [architecture](docs/architecture.md)

Below a schematic representation of how the different parts of tuxifier work together.
```mermaid
flowchart LR
HOSTVARS["<div style='text-align:left;line-height:1.15'><b>host_vars/installer.yml</b><br/>• ansible_tuxifier__installdistribution<br/>&nbsp;&nbsp;◦ name<br/>&nbsp;&nbsp;◦ version<br/>• ansible_tuxifier__installdisk<br/>&nbsp;&nbsp;◦ partitioning scheme<br/>&nbsp;&nbsp;◦ LVM layout</div>"]

PLAYBOOK["<b>tuxifier-playbook</b>"]

subgraph DRACUT["<a href='https://github.com/Geertsky/dracut-incubator' target='_blank' style='color:black;text-decoration:none;font-weight:bold'>dracut-incubator</a>"]
direction LR
SSHD["dracut-sshd"] --> PYTHON["python-nest"]
end

COLLECTION["<div style='text-align:left;line-height:1.15'><b>tuxifier collection</b><br/>• partition the disk<br/>• install OS<br/>• tell initramfs to continue<br/>&nbsp;&nbsp;OR<br/>• tell initramfs to shutdown</div>"]

HOSTVARS --> PLAYBOOK
PLAYBOOK --> SSHD
PYTHON --> COLLECTION

click HOSTVARS "https://github.com/Geertsky/tuxifier-playbook/tree/main/inventory"
click PLAYBOOK "https://github.com/Geertsky/tuxifier-playbook"
click SSHD "https://github.com/gsauthof/dracut-sshd"
click PYTHON "https://github.com/Geertsky/python-nest"
click COLLECTION "https://github.com/Geertsky/tuxifier"
```
## Where this fits

This repository is one of four that make up the tuxifier installer:

| Repository | Role |
|---|---|
| [dracut-incubator](https://github.com/Geertsky/dracut-incubator)  | The dracut module that puts the packed python-nest environment in an initramfs and holds the boot until the install is done |
| [python-nest](https://github.com/Geertsky/python-nest) | The conda recipes and the environment that make up the python-nest environment |
| [tuxifier](https://github.com/Geertsky/tuxifier) | The ansible collection that runs inside that initramfs and installs the OS |
| `tuxifier-playbook`(this one) | An example playbook and inventory |
## Quick-start
_This quick start assumes that you are using virt-manager._

For demonstration purposes there are initramfs images available for:
* rocky8
* rocky9
* rocky10

With each of them an installation of either supplied version can be performed. For other versions, they'll have to be added.<br>
The version used only makes a difference when the `ansible_tuxifier__continue_install` host variable is set to `true`. In that case the kernel version used needs to be available for the target installation.<br>
For example, the Rocky Linux 9 initramfs can install any supported target when ansible_tuxifier__continue_install is false. When it is true, the target repository must provide the exact running kernel package.<br>
Therefore, this image can continue booting only a compatible EL9 target whose repository contains kernel-core-5.14.0-687.42.1.el9_8.x86_64.


The three initramfs and vmlinuz images available:
* [incubator-initramfs-4.18.0-553.155.1.el8_10.x86_64.img](https://verweggistan.eu/incubator-initramfs-4.18.0-553.155.1.el8_10.x86_64.img) & [vmlinuz-4.18.0-553.155.1.el8_10.x86_64](https://verweggistan.eu/vmlinuz-4.18.0-553.155.1.el8_10.x86_64)
* [incubator-initramfs-5.14.0-687.42.1.el9_8.x86_64.img](https://verweggistan.eu/incubator-initramfs-5.14.0-687.42.1.el9_8.x86_64.img) & [vmlinuz-5.14.0-687.42.1.el9_8.x86_64](https://verweggistan.eu/vmlinuz-5.14.0-687.42.1.el9_8.x86_64)
* [incubator-initramfs-6.12.0-211.44.1.el10_2.x86_64.img](https://verweggistan.eu/incubator-initramfs-6.12.0-211.44.1.el10_2.x86_64.img) & [vmlinuz-6.12.0-211.44.1.el10_2.x86_64](https://verweggistan.eu/vmlinuz-6.12.0-211.44.1.el10_2.x86_64)

The ssh private and public key required to access these initramfs images are available from:
* [id-tuxifier_ed25519](https://verweggistan.eu/id-tuxifier_ed25519)
* [id-tuxifier_ed25519.pub](https://verweggistan.eu/id-tuxifier_ed25519.pub)
>[!CAUTION]
>The demonstration private key is publicly available and is also installed in the target system. Anyone with network access to the machine can authenticate as root. Use these images only with disposable virtual machines on an isolated network, and replace or remove the key before exposing the system to another network.

### Creation of a virtual machine

Define a new virtual machine using virt-manager. An existing virtual machine can be used as well, but its disk has to be wiped or add `-e ansible_tuxifier__reinstall=true -e ansible_tuxifier__safe_mode=false`, see [Options of the playbook](#options-of-the-playbook).

In the `hardware details` of the virtual machine choose `Boot options` and enable the **Direct kernel boot** option.<br>
For the `kernel path:` and `Initrd path:` choose either of the three combinations of initramfs images and vmlinuz images. _But obviously of the same version._

For the `Kernel args` fill the following:
```
rd.neednet=1 root=LABEL=root enforcing=0 console=tty0 console=ttyS0
```
_Except for the `console` options, All options except the console arguments are required. Set root to the root file system that the newly installed system will use._

Starting the virtual machine should repeatedly display:<br>
`00:00:07: Waiting for Ansible;`

That indicates the ram disk a ready for Ansible instructions.
### Installation of the tuxifier Ansible collection and the storage role

To install the `tuxifier` collection, issue the following `ansible-galaxy` command:
```sh
ansible-galaxy collection install git+https://github.com/Geertsky/tuxifier.git
```

The collection needs release 1.23.0 or newer of the role [linux-system-roles.storage](https://github.com/linux-system-roles/storage) to create the storage layout.
The tuxifier collection contains an `ansible-galaxy` `requirements.yml` file. This can be used to install the `linux-system-roles.storage` role:
```sh
ansible-galaxy install -r ~/.ansible/collections/ansible_collections/geertsky/tuxifier/requirements.yml
```
The role README of the collection explains [why the version matters](https://github.com/Geertsky/tuxifier/blob/main/roles/ansible_tuxifier/README.md#roles).

### Define the host variables for the target installation

In this repository there are a number of example target installations defined (see [inventory/host_vars](inventory/host_vars)).

This quick-start assumes the hostname for the target is one of the `installer` group in [inventory/inventory.ini](inventory/inventory.ini), for example `installer9-bios` or `installer9-uefi`

```sh
cd inventory/host_vars/
ln -sf rocky9-bios.yml installer9-bios.yml
# For UEFI instead:
# ln -sf rocky9-uefi.yml installer9-uefi.yml
cd ../../
```

>[!IMPORTANT]
>The example host variables assume that the virtual machine has a VirtIO disk. The first VirtIO disk normally appears as `/dev/vda`, so the examples use `/dev/vda` as `name` and in `disks` of the `ansible_tuxifier__installdisk` pool. Change this value if the installation disk uses another device path.

### Starting the playbook

```sh
ansible-playbook -l installer9-bios playbook.yml
```
> [!WARNING]
> This playbook installs on an empty disk without further warning! With `ansible_tuxifier__safe_mode=false` it also destroys existing data.

### Options of the playbook

The following variables can be set on the command line with `-e`:

| Variable | Default | Description |
| --- | --- | --- |
| `ansible_tuxifier__safe_mode` | `true` | Nothing is destroyed and nothing is written to an existing install. Disks without any signature are still installed. When the disks hold anything that is not part of the layout, the run stops. Set it to `false` to install on a used disk or an existing layout; whatever does not match the layout is removed. Can only be overridden with `-e`, not in the host variables. |
| `ansible_tuxifier__reinstall` | `false` | Wipe all installation disks and install again. Needs `ansible_tuxifier__safe_mode=false`. |
| `ansible_tuxifier__continue_install` | `false` | When `false` the machine is powered off after the install; disable **Direct kernel boot** to start the installed system. When `true` the boot continues into the installed system and the playbook imports the tasks from `continue_install.yml` which currently installs a demo website. This needs the kernel version of the initramfs in the installed system, which is only selected during the install: for a disk installed with `false`, install again using `ansible_tuxifier__reinstall`. Can also be set in the host variables. |

For example, to wipe the disk of an earlier installation and install again:

```sh
ansible-playbook -l installer9-bios playbook.yml -e ansible_tuxifier__reinstall=true -e ansible_tuxifier__safe_mode=false
```

See the [role README](https://github.com/Geertsky/tuxifier/blob/main/roles/ansible_tuxifier/README.md#ansible_tuxifier__safe_mode) of the collection for the details.

## Testing

The checks are run with [tox](https://tox.wiki), the settings are in `tox.ini`. `tox` runs `yamllint`, `ansible-lint`, `codespell`, `markdownlint`, `shellcheck` and `syntax-check`.

The playbooks use `geertsky.tuxifier.ansible_tuxifier`. The environments install the checkout `../tuxifier` into a temporary collections path, so the local checkout is checked and not a released version. `TUXIFIER_COLLECTION=/path/to/tuxifier tox` uses another checkout.

`syntax-check` runs `ansible-playbook --syntax-check` with a throwaway inventory, because the real one needs the `inventory/host_vars/installer*.yml` links that are not in git.

The installation of a distribution in virtual machines is tested in the `tuxifier` repository, see [Testing](https://github.com/Geertsky/tuxifier#testing) in its README: the environments there run the role on the initramfs of dracut-incubator for Rocky Linux, RHEL, AlmaLinux and Fedora, on BIOS and UEFI, in several storage layouts, and one of them (`demo`) sets up the demo site of this playbook on the installed system. The [testing documentation](https://github.com/Geertsky/tuxifier/blob/main/tests/README.md) describes the test environment. Running this playbook itself in the libvirt VMs `installer{9,10}-{bios,uefi}` is done with the skill `/tuxifier:test-installers` and is not part of tox.
