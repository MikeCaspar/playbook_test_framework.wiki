When creating a test role of your own, please consider the design guidelines first.

When possible, try to refactor roles to use existing modules if possible. For instance, the testForFolder role uses the ansible "stat" module. This allows greater compatibility between Operating Systems and Environments and less work as ansible versions change.

