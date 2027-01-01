# ABAP AI Bridge: Installation of the demos

Installs the [demos](https://github.com/abap-ai-bridge/ai-bridge-demo) of the [ABAP AI Bridge](https://github.com/abap-ai-bridge/ai-bridge-base) with the [abapgit-installation-kit](https://github.com/brandeis-consulting/abapgit-installation-kit), and nothing else. This repository holds only the [description](installer/installation-descriptor.json) for the kit, no ABAP code.

**The bridge must already be installed**, for S/4HANA and ABAP Platform from 2023 on with [ai-bridge-s4-install](https://github.com/abap-ai-bridge/ai-bridge-s4-install). That includes [ai-bridge-fiori](https://github.com/abap-ai-bridge/ai-bridge-fiori), which the purchase order demo needs for its tools on RAP objects. Without the bridge the demos cannot be activated. The kit does not check this.

**Do not install the demos in a production system.** The data is invented, and the product works without it.

**Status:** the demos run on ABAP Platform 2023. **The installation with this description has never been run.** Start in a sandbox.

| Repository | Package | Content |
| --- | --- | --- |
| [ai-bridge-demo](https://github.com/abap-ai-bridge/ai-bridge-demo) | `ZAIB_DEMO` | demos with their own tables, tools and processes |

## Installation

1. Install the bridge first. The kit is in the system then. Update the bridge before you update the demos.
2. Start `ZAIK_INSTALL_AND_REPAIR` with the entry repository `https://github.com/abap-ai-bridge/ai-bridge-demo-install` and choose **Load**.
3. Enter the root package of the bridge, for example `ZAIB`, and your workbench request.
4. Make a test run, read the critical steps, then run all steps.

An uninstall with this entry repository removes only the demos, with their tables and data. The bridge stays. Settings that the setup classes wrote into the tables of the bridge stay too, for example the access point `DEMO`. Withdraw or delete them in the maintenance app first.

If your system has the demos from an older version of ai-bridge-base or ai-bridge-agent, [move them](https://github.com/abap-ai-bridge/ai-bridge-demo#move-from-the-product) before you run the kit, otherwise objects and data can be deleted.

## After the installation

The demos have no data yet. Start the setup classes that the [README of the demos](https://github.com/abap-ai-bridge/ai-bridge-demo#order-demo) names, with F9 in ADT. Only the demos in which ABAP asks a model need the [setup for a model](https://github.com/abap-ai-bridge/ai-bridge-onprem#setup), and every run of them costs money at the provider.

## License

Apache License 2.0
