<!-- LTeX: dictionary+=tuxifier dictionary+=Tuxifier dictionary+=libblockdev dictionary+=dracut -->
# Architecture

Tuxifier is made up of different projects. These projects are:

- [Tuxifier-playbook](https://github.com/tuxifier-playbook)

- [Tuxifier-tasks-collection](https://github.com/Geertsky/tuxifier)

- [Tuxifier-runtime](https://github.com/Geertsky/python-nest)

- [Tuxifier-boot](https://github.com/Geertsky/dracut-incubator)

## This document

This documentation is a high-level architectural document. Because of this the names used are an abstraction layer above the actual implementation.
The table below shows the names in this document and their corresponding names in the tuxifier implementation:

| Architecture name | Implementation name|Comment|
|-------------------|---------------------|------|
|Tuxifier-tasks-collection|[tuxifier](https://github.com/Geertsky/tuxifier)|The `tuxifier-tasks-collection` is implemented in the tuxifier collection. It contains the tasks and the modules required to fulfill these tasks|
|Tuxifier-runtime|[python-nest](https://github.com/Geertsky/python-nest)|As the runtime environment is basically a python environment, the `Tuxifier runtime environment` is implemented with the `python-nest` conda environment. This conda environment contains all the python requirements to be able to perform the tasks of the `tuxifier` collection.|
|Tuxifier-boot|[dracut-incubator](https://github.com/Geertsky/dracut-incubator)|The `tuxifier-boot` is implemented as a dracut module. This dracut module ensures the `Tuxifier-runtime` environment, or `python-nest` conda environment, is included in the initial ram disk among other things.(See: [Tuxifier boot](#tuxifier-boot)).|
## Tuxifier-playbook

The tuxifier-playbook is just a simple playbook that imports the `ansible_tuxifier` role of the Tuxifier-tasks-collection.

## Tuxifier-tasks-collection

At the heart of Tuxifier is the Tuxifier-tasks-collection. The Tuxifier-tasks-collection consists of the tasks to partition a disk and install an OS on it.

## Tuxifier-runtime

Tuxifier-runtime is a runtime environment that is completely independent and portable.<br>
The Tuxifier-runtime environment is an additional layer on top of the OS that enables the execution of the tasks specified in the Tuxifier-tasks-collection.
For the Tuxifier-runtime, a [conda Python environment](https://docs.conda.io/projects/conda/en/stable/) is built. The Tuxifier-runtime consists of:

- Python
- Basic Linux tools
- Partitioning tools
- Package installation and download tools

## Tuxifier-boot

Tuxifier-boot creates a boot environment with an ssh server and with the Tuxifier-runtime environment included.<br>
This makes it possible for the Tuxifier-tasks-collection to be executed at boot time.<br>
It pauses the execution flow of the initial ram disk just before the root file system would be mounted. This ensures the tuxifier-tasks-collection can execute its tasks before the root file system is expected to be ready.<br>

# Tuxifier execution flow

Tuxifier-boot pauses execution just before the root file system with the installation gets mounted.
This happens really early, within the first seconds, when you boot your server.

At that point, the Tuxifier-tasks-collection, initiated on a different control server, uses the tuxifier-runtime environment which is embedded in the initial ram disk to partition the disk and install an OS onto it.
Finally, it triggers continuation of the boot process which either boots the target machine to the just installed operating system, or powers off the target machine.

# Components and Relationships

## Preparation

Below the graphical representation of how <b>tuxifier-runtime</b> is implemented by <b>python-nest</b>, and how <b>tuxifier-boot</b> is implemented by <b>dracut-incubator</b>.
```mermaid
---
title:
config:
  look: classic
  theme: base
  themeVariables:
    background: "#ffffff"
    primaryColor: "#f5f7f8"
    primaryTextColor: "#173238"
    primaryBorderColor: "#71878c"
    lineColor: "#587078"
---
flowchart TB
  %% ==================== PREPARATION ====================
  subgraph PREP["PREPARATION — prerequisite builds before installation"]
    direction TB

    subgraph PYBUILD["Build python-nest(<i>tuxifier-runtime</i>)"]
      direction LR
      CF["conda-forge channel"]:::support
      GC["geertsky channel"]:::support
      CONDA["Conda"]:::support
      TPBUILD["python-nest<br/>(<i>tuxifier-runtime</i>)<br/>Conda environment"]:::tuxpy
      PACK["conda-pack"]:::support
      SQ["python-nest.squashfs"]:::artifact

      CF -.->|"supplies packages"| CONDA
      GC -.->|"supplies packages"| CONDA
      CONDA -->|"creates environment"| TPBUILD
      TPBUILD --> PACK
      PACK -->|"pack as SquashFS"| SQ
    end

    subgraph BOOTBUILD["Build boot environment"]
      direction LR
      DTBUILD["dracut-incubator<br/>(<i>tuxifier-boot</i>)"]:::dracutTux
      SSHDBUILD["dracut-sshd"]:::support
      DRACUT["dracut"]:::support
      INIT["Customized initramfs"]:::custinitramfs

      DTBUILD -->|"<i>depends on</i>"| SSHDBUILD
      DTBUILD -->|"module used by"| DRACUT
      SSHDBUILD -->|"module used by"| DRACUT
      DRACUT -->|"generates"| INIT
    end

    SQ <-.->|"embeds python-nest<br/>(<i>tuxifier-runtime</i>)"| DTBUILD

  end

  %% ==================== LINKS ====================
  click DTBUILD "https://github.com/Geertsky/dracut-incubator/blob/HEAD/94incubator/module-setup.sh" "dracut-incubator build integration" _blank
  click TPBUILD "https://github.com/Geertsky/python-nest/blob/HEAD/README.md" "python-nest build and runtime documentation" _blank

  %% ==================== STYLING ====================
  classDef tuxifier fill:#0F6F73,stroke:#084B4E,color:#FFFFFF,stroke-width:2px
  classDef dracutTux fill:#2B8C87,stroke:#17615E,color:#FFFFFF,stroke-width:2px
  classDef tuxpy fill:#63B7AE,stroke:#2C7771,color:#102F31,stroke-width:2px
  classDef support fill:#F3F5F6,stroke:#819297,color:#173238
  classDef artifact fill:#E8ECEE,stroke:#687C82,color:#173238
  classDef note fill:#FFFFFF,stroke:#87999E,color:#173238,stroke-dasharray:4 3
  classDef prepKey fill:#EEF5F4,stroke:#6B918D,color:#173238
  classDef installKey fill:#F4F5F6,stroke:#7A858A,color:#173238
  classDef custinitramfs fill:#E8ECEE,stroke:#FFFD00,stroke-width:5pt

  style PREP fill:#F8FCFB,stroke:#6B918D,stroke-width:2px
  style PYBUILD fill:#FFFFFF,stroke:#A6B8B6
  style BOOTBUILD fill:#FFFFFF,stroke:#A6B8B6
```

## Installation


```mermaid
---
title:
config:
  look: classic
  theme: base
  themeVariables:
    background: "#ffffff"
    primaryColor: "#f5f7f8"
    primaryTextColor: "#173238"
    primaryBorderColor: "#71878c"
    lineColor: "#587078"
---
flowchart TB
  %% ==================== INSTALLATION: CONTROLLER ====================
  subgraph INSTALL["INSTALLATION"]
    direction TB

    subgraph BOOTIN[" "]
      direction LR
      INIT["Customized initramfs"]:::custinitramfs
      KERNEL["Linux kernel"]:::artifact
    end
    BOOTREQ["Target installation-environment boot prerequisites"]:::note
    INIT --> BOOTREQ
    KERNEL --> BOOTREQ
    BOOTREQ-.->|<i>PXE/iPXE/ISO/BMC</i>| IR

  %% ==================== SHARED DISTRIBUTION REPOSITORY ====================
  RPMREPO["Distribution RPM repository<br/><br/><i>provides package metadata to resolver</i>"]:::repo
  RPMREPO -.-> RES
  RPMREPO -.->|"supplies OS packages"| EXEC
  RES -.->|"resolved RPM URLs"| EXEC
  ORCH -.->|"SSH"| SSHD


    subgraph CTRL["Ansible controller"]
      direction TB
      HV["<b>Host&nbsp;variables</b><br/>•&nbsp;Disk&nbsp;layout<br/>•&nbsp;Target&nbsp;distribution<br/>•&nbsp;continue_install"]:::support
      PLAY["Ansible&nbsp;playbook"]:::support
      ORCH["geertsky.tuxifier<br/>(<i>tuxifier&#8209;tasks&#8209;collection</i>)<br/>Task orchestration"]:::tuxifier
      RES["RPM dependency resolver<br/>geertsky.tuxifier · Python DNF API"]:::tuxifierSmall

      HV -.-> PLAY
      PLAY -->|"invokes"| ORCH
      ORCH -->|"delegated to localhost"| RES
    end

    %% ==================== INSTALLATION: TARGET ====================
    subgraph TARGET["Target machine"]
      direction TB

      subgraph IR["initramfs — Boot environment"]
        direction TB
        DT["<b>dracut-incubator<br/></b>(<i>tuxifier-boot</i>)<br/><ul><li><b>Initialization</b><ul><li>mounts&nbsp;python&#8209;nest<br/>(<i>tuxifier-runtime</i>)</li></ul></li><li><b>Boot control</b><ul><li>pauses boot</li></ul></li></ul>"]:::dracutTux
        SSHD["dracut-sshd"]:::support
        EXEC["geertsky.tuxifier<br/>(<i>tuxifier&#8209;tasks&#8209;collection</i>)<br/>Installation task execution"]:::tuxifier

        subgraph TPENV["python-nest&nbsp;(<i>tuxifier&#8209;runtime</i>)"]
          direction TB
          PY["Python runtime"]:::tuxpy
          DISK["Disk and filesystem tools"]:::runtime
          PKG["Package installation and download tools"]:::runtime
        end

        DT -->|"mounts"| TPENV
        SSHD -->|"enables remote task execution"| EXEC
        EXEC -->|"uses python-nest and installation tools embedded in the initramfs"| TPENV
        PY --- DISK
        DISK --- PKG
      end

      OS["OS root file system"]:::artifact
      DEC{"continue_install + kernel check"}:::decision
      CONT["<b>Continue boot into installed OS</b><br/>continue_install = true AND<br/>installed kernel = running kernel"]:::outcome
      OFF["<b>Power off</b><br/>continue_install = false OR kernel mismatch<br/>installed kernel may differ when false"]:::outcome

      EXEC -->|"installs"| OS
      EXEC --> DT
      DT -->|"boot remains paused until installation is finished"| DEC
      DEC -->|"continue"| CONT
      DEC -->|"power off"| OFF
      CONT --> OS
    end
  end


  %% ==================== INVISIBLE POSITIONING ONLY ====================
  %% Shared upstream anchor encourages initramfs and kernel onto the same row.
  %% No invisible edge between them: that would impose a vertical ordering.
  HV ~~~ BOOTIN
  %% Encourage the repository to sit one row below the boot inputs.
  PLAY ~~~ RPMREPO

  %% ==================== LINKS ====================
  click ORCH "https://github.com/Geertsky/tuxifier" "geertsky.tuxifier overview and orchestration" _blank
  click RES "https://github.com/Geertsky/tuxifier/blob/main/plugins/modules/generate_minimal_install_info.py" "RPM dependency resolver source" _blank
  click EXEC "https://github.com/Geertsky/tuxifier/blob/main/roles/ansible_tuxifier/tasks/main.yml" "Installation task execution" _blank
  click DEC "https://github.com/Geertsky/tuxifier/blob/main/roles/ansible_tuxifier/tasks/continue_install.yml" "Continuation decision source" _blank
  click DT "https://github.com/Geertsky/dracut-incubator/blob/HEAD/README.md" "dracut-incubator runtime overview" _blank
  click TPTITLE "https://github.com/Geertsky/python-nest/blob/HEAD/README.md" "python-nest build and runtime documentation" _blank

  %% ==================== STYLING ====================
  classDef tuxifier fill:#0F6F73,stroke:#084B4E,color:#FFFFFF,stroke-width:2px
  classDef tuxifierSmall fill:#0F6F73,stroke:#084B4E,color:#FFFFFF,stroke-width:1.5px,font-size:12px
  classDef dracutTux fill:#2B8C87,stroke:#17615E,color:#FFFFFF,stroke-width:2px
  classDef tuxpy fill:#63B7AE,stroke:#2C7771,color:#102F31,stroke-width:2px
  classDef runtime fill:#DDF1EE,stroke:#78AAA5,color:#173238
  classDef support fill:#F3F5F6,stroke:#819297,color:#173238
  classDef artifact fill:#E8ECEE,stroke:#687C82,color:#173238
  classDef repo fill:#ECEFF1,stroke:#71858A,color:#173238
  classDef decision fill:#FFF8E8,stroke:#A3843E,color:#3C331D,stroke-width:2px
  classDef outcome fill:#FFFFFF,stroke:#87999E,color:#173238
  classDef prepKey fill:#EEF5F4,stroke:#6B918D,color:#173238
  classDef installKey fill:#F4F5F6,stroke:#7A858A,color:#173238
  classDef custinitramfs fill:#E8ECEE,stroke:#FFFD00,stroke-width:5pt

  style BOOTIN fill:none,stroke:none
  style INSTALL fill:#FAFBFB,stroke:#7A858A,stroke-width:2px
  style CTRL fill:#FFFFFF,stroke:#8B9A9E,stroke-width:2px
  style TARGET fill:#FFFFFF,stroke:#8B9A9E,stroke-width:2px
  style IR fill:#F5F8F8,stroke:#91A6AA,stroke-width:2px
  style TPENV fill:#F0FAF8,stroke:#63A39D,stroke-width:2px
```
