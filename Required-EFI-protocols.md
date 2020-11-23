Currently EBBR indicates the mandatory EFI protocols primarily by citing from the UEFI specification (section 2.6 Requirements). This brings in a lot of conditional platform specific requirements that are not approprate for embedded systems (see [#60](https://github.com/ARM-software/ebbr/issues/60)).

# What is implemented (today) in u-boot?

| Protocol                            | Comment |
|-|-
| EFI_DEVICE_PATH_PROTOCOL            | available |
| EFI_DEVICE_PATH_TO_TEXT_PROTOCOL    | Only nodes used in U-Boot supported |
| EFI_DEVICE_PATH_UTILITIES_PROTOCOL  | available |
| EFI_UNICODE_COLLATION_PROTOCOL2     | available |
| EFI_DRIVER_BINDING_PROTOCOL         | can be consumed by ConnectController() |
| EFI_SIMPLE_TEXT_INPUT_PROTOCOL      | available |
| EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL   | available, toggle key cannot be set |
| EFI_SIMPLE_TEXT_OUTPUT              | available |
| EFI_BLOCK_IO_PROTOCOL               | available |
| EFI_SIMPLE_FILE_SYSTEM_PROTOCOL     | available, FAT bugs to be resolved, _EX functions not implemented |
| EFI_LOADED_IMAGE_PROTOCOL           | available |
| EFI_GRAPHICS_OUTPUT_PROTOCOL        | available |
| EFI_HII_STRING_PROTOCOL             | stub for SCT |
| EFI_HII_DATABASE_PROTOCOL           | available, only needed for SCT |
| EFI_HII_CONFIG_ROUTING_PROTOCOL     | stub for SCT |
| EFI_LOAD_FILE2_PROTOCOL             | experimental support to provide initrd to Linux |
| EFI_RNG_PROTOCOL                    | available if DM_RNG driver available |
| EFI_SIMPLE_NETWORK_PROTOCOL         | available, only required services |
| EFI_PXE_BASE_CODE_PROTOCOL          | stub for old versions of GRUB |

Cf. https://github.com/U-Boot-EFI/u-boot-sct-results/blob/master/PlatformConfig.ini

# What is currently implicitly included via section 2.6?

* LoadImage() should support EFI_LOAD_FILE2_PROTOCOL and EFI_LOAD_FILE_PROTOCOL
* ConnectController() should support EFI_DRIVER_FAMILY_OVERRIDE_PROTOCOL, EFI_PLATFORM_DRIVER_OVERRIDE_PROTOCOL, EFI_BUS_SPECIFIC_DRIVER_OVERRIDE_PROTOCOL

# Draft Text for Requirements List

EBBR compliant platform shall conform to a subset of the [UEFI]_ spec as listed
in this section.
Normally, UEFI compliance would require full compliance with all items listed
in section 2.6 of the UEFI spec.
However, the EBBR target market has a reduced set of requirements,
and so some UEFI features are omitted as unnecessary.

This section overrides the requirements of [UEFI]_ § 2.6 for EBBR compliance.

## Required Elements

### EFI_SYSTEM_TABLE

Implement full access to UEFI Boot services, UEFI Runtime Services, consoles, and the system configuration tables.

### EFI_BOOT_SERVICES

All methods for boot services must be exist, even for behaviour that is not implemented. Methods shall return the appropriate error code for any unimplemented behaviour.

Method Specific Notes
| Method | Note
|-|-
| ConnectController | The ConnectController() method is not required to implement support for EFI_PLATFORM_DRIVER_OVERRIDE_PROTOCOL, EFI_DRIVER_FAMILY_OVERRIDE_PROTOCOL, or EFI_BUS_SPECIFIC_DRIVER_OVERRIDE_PROTOCOL.
| LoadImage | LoadImage is only required to implement support for EFI_SIMPLE_FILE_SYSTEM_PROTOCOL, and does not need to implement EFI_LOAD_FILE_PROTOCOL or EFI_LOAD_FILE2_PROTOCOL support.

** ACTION from 23/11/2020: Determine if U-Boot should just go ahead and implement full LoadImage support for the above.

### EFI_RUNTIME_SERVICES

All methods for runtime services must be implemented, even for behaviour that is not implemented. Methods shall return the appropriate error code for any unimplemented behaviour.

**Action: Deal with EFI_RUNTIME_SERVICES requirements table to be clearer
** Put table in this location

### Required Protocols

The following protocols must be implemented as described below

| Protocol | Notes
|-|-
| EFI_LOADED_IMAGE_PROTOCOL
| EFI_DEVICE_PATH_PROTOCOL
| EFI_DEVICE_PATH_UTILITIES_PROTOCOL
| EFI_DEVICE_PATH_TO_TEXT_PROTOCOL
| EFI_SIMPLE_TEXT_INPUT_PROTOCOL
| EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL
| EFI_HII_STRING_PROTOCOL | required for EFI shell, SCT ??
| EFI_HII_DATABASE_PROTOCOL | required for EFI shell, SCT ??
| EFI_HII_CONFIG_ROUTING_PROTOCOL | required for EFI shell, SCT ??
| EFI_BLOCK_IO_PROTOCOL
| EFI_SIMPLE_FILE_SYSTEM_PROTOCOL
| EFI_RNG_PROTOCOL | Required if platform has a suitable hardware entropy source

### Optional Protocols

The following protocols are required by UEFI section 2.6, but are optional for EBBR compliance.
Reasoning for protocols being optional is given below

| Protocol | Reason for being optional
|-|-
| EFI_LOADED_IMAGE_DEVICE_PATH_PROTOCOL
| EFI_DECOMPRESS_PROTOCOL | Seldom used interface, deemed unnecessary for primarly use cases
| EFI_DISK_IO_PROTOCOL | Deemed unnecessary as primary use cases use either the SIMPLE_FILE_SYSTEM_PROTOCOL, or the BLOCK_IO_PROTOCOL directly.
| EFI_NETWORK_INTERFACE_IDENTIFIER_PROTOCOL
| EFI_EDID_* | Deemed unnecessary for primary use cases

Required Global Variables
-------------------------

EBBR compliant platforms are required to implement the following Global
Variables as found in [UEFI]_ § 3.3.
All other Global Variables are optional.

| Variable Name     | Description
|-|-
| Boot####          | A boot load option. #### is a numerical hex value
| BootCurrent       | The boot option that was selected for the current boot
| BootNext          | The boot option that will be used for the next boot only
| BootOrder         | An ordered list of boot options. Firmware will attempt each Boot#### entry in this order

