## Agenda

- Housekeeping items
- Issue review
- EBBR testing progress (Grant)
- EBBR Scope -- doing a better job to describe the purpose of EBBR
- DT security profiles (Joakim)
- Tightening requirements as U-Boot implementation matures (make fewer
  things optional)
- Security requirements - Secure boot and secure capsule update

## Attendees

- Takahiro AKASHI

# Notes

## Questions

- Timing 
-- Clashes with system devicetree
-- May alternate with Asia friendly times

- Issue Review

- EFI_RNG issue #31

Meta-question: do we require security requirements to EBBR?
- KASLR won't work without EFI_RNG
- EBBR has historically dealt only with the firmware->OS interfaces; early boot security is not covered
- Tentative way forward: Have additional security option to EBBR; patches to be reviewed on list when written.