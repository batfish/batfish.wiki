Out of the box Batfish supports many vendors, devices, protocols, and other configuration, however it is possible that *your network* uses a feature or a variant that is not fully supported. When this happens, the `init-snapshot` command will report that some files contained unrecognized lines. For example:

```
STATISTICS
  Parsing results:
    Parsed successfully: 27
    Contained unrecognized line(s): 3
```

To see more information about the parse status of the network, use the `get initinfo` command to see more detail.

```
    RedFlag MISCELLANEOUS : Unrecognized Line: 11: ip acess-list typo-in-access-list:  (Batfish parser context: [cisco_configuration]) SUBSEQUENT LINES MAY NOT BE PROCESSED CORRECTLY
```

The effect of an unrecognized line is usually local: Batfish's parser has a recovery strategy that aims to skip just the unrecognized line, resuming (correctly) where it left off. However, some parse failures cause large blocks of consecutive lines to be skipped until the parser re-synchronizes at the next top-level construct.

We welcome contributions improving parser support for the new command variants that your network uses! Please inquire on the  [`batfish-org` Slack](https://batfish-org.slack.com/) or file an issue here for more information.