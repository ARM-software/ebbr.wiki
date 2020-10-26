Currently EBBR indicates the mandatory EFI protocols primarily by citing from the UEFI specification (section 2.6 Requirements). This brings in a lot of conditional platform specific requirements that are not approprate for embedded systems (see [#60](https://github.com/ARM-software/ebbr/issues/60)).

# What is implemented (today) in u-boot?

| Protocol                            | Comment                             |
| ----------------------------------- | ----------------------------------- |
| EFI_DEVICE_PATH_PROTOCOL            | available                           |
| ----------------------------------- | ----------------------------------- |
| EFI_DEVICE_PATH_TO_TEXT_PROTOCOL    | Only nodes used in U-Boot supported |
| ----------------------------------- | ----------------------------------- |
| EFI_DEVICE_PATH_UTILITIES_PROTOCOL  | available                           |

# What is currently implicitly included via section 2.6?