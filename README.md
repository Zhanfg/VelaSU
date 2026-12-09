# VelaSU

> **Development has moved private.** Active development of this project continues in a private repository. This public repository is kept as a snapshot record; future public updates, when available, will arrive as versioned releases rather than incremental commits.
>
> 本项目的主要开发已转入私有仓库持续进行。本公开仓保留为阶段性快照，后续公开更新将以版本发布形式同步，不再逐提交推送。

Experimental privilege, module, recovery, and system-extension framework for Xiaomi Vela / NuttX wearables.

> **Safety status:** early research. The current development phase is intentionally runtime-only and must not modify the bootloader, firmware partitions, early boot path, OTA/recovery path, or Bluetooth initialization path.

Initial hardware target: **Xiaomi Smart Band 10 Pro (CN)**.

Development starts on `dev/bootstrap-probe`. `main` is kept minimal until the runtime bootstrap/probe chain is validated on-device.
