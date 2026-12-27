# Orbital — Distributed SSH Orchestration & Network Stress Testing Framework

Orbital is a Python research project with a Tkinter command-and-control (C2) interface and two network stress-testing agents. The controller manages Linux nodes over SSH, transfers files through SCP, runs remote commands and displays activity reported by the agents.

> **Authorized lab use only.** Orbital can generate denial-of-service traffic and disrupt other systems. Restrict use to isolated environments you own or have explicit written permission to test. The software does not enforce this boundary.

## Architecture

| Component | Responsibility |
| --- | --- |
| [`controller_gui.py`](controller_gui.py) | Desktop interface for node management, status checks, file transfers, remote shell access and monitoring. |
| [`agents/stresstest.py`](agents/stresstest.py) | Handles network and transport protocols as well as HTTP requests. This module spans multiple OSI layers. |
| [`agents/webstress.py`](agents/webstress.py) | Handles web traffic and TLS connections. |
| [`docs/nodes.example.json`](docs/nodes.example.json) | Sample inventory with placeholder addresses and local key paths. |

### Protocol layers

The interface uses **L3** and **L7** as shorthand for the two agent files. These labels do not classify every operation in each file. IP and ICMP belong to the network layer (L3), TCP and UDP to the transport layer (L4), and HTTP to the application layer (L7). HTTP remains an application protocol when carried over TLS.

### What the status panel measures

The **Check** page reports SSH reachability, the Python version returned by the node and whether the two expected script files are present. An **OK** beside **L3** or **L7** means the corresponding file exists. The check does not verify its contents, confirm it matches the repository version or establish that it works.

## Runtime requirements

The Python code imports only standard-library modules. The controller also relies on software installed on the host.

| Role | Intended environment | Dependencies |
| --- | --- | --- |
| Controller | Windows 10 or 11 | Python 3.10+ with Tkinter and Tcl/Tk, plus the system OpenSSH client tools (`ssh` and `scp`). |
| Nodes | Linux | Python 3.10+ and an SSH service. |

The repository contains no automated compatibility test suite for these environments.

## Configuration and privacy

The example inventory lives in [`docs/nodes.example.json`](docs/nodes.example.json). When run from source, the controller reads and writes its local inventory in `nodes.json` beside `controller_gui.py`.

Each entry contains a display name (`name`), host address (`ip`), SSH account (`user`), port (`port`) and an optional local private-key path (`key`). The path refers to a file on the controller machine. The inventory stores these values in plain text.

Keep real inventories, keys and reports out of version control. The [ignore rules](.gitignore) cover `nodes.json` and several common key filenames, but do not protect every possible credential file.

## Security limitations

- **SSH server identity.** The controller uses `StrictHostKeyChecking=no` for SSH and SCP. This permits automatic acceptance of new host keys and can allow changed keys under some conditions. SSH encrypts the connection, but the controller does not require strict verification of the remote host.
- **TLS server identity.** Both agents contain TLS contexts that disable certificate and hostname verification. Connections using those contexts do not authenticate the remote server.
- **Scope and permissions.** The controller can run commands with the privileges of the configured SSH account. There is no built-in allowlist restricting destinations to an approved lab.
- **Validation.** The status panel and reported counters do not establish the effectiveness of individual methods or their impact on a remote service.

## Distribution

The current branch contains source code and documentation. No prebuilt executable is included.

## License

[MIT License](LICENSE)
