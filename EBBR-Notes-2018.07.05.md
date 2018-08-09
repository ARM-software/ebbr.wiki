# 5 July 2018

## Attendees

* Andreas Färber (SUSE)
* Alex Graf (SUSE)
* Rob Herring (Linaro)
* Udit Kumar (NXP)
* Grant Likely (Arm)
* Bill Mills (TI)
* Peter Robinson (Red Hat)
* Tom Rini (Konsulko)
* Daniel Thompson (Linaro)
* Dong Wei (Arm)

### Agenda:



*   Progress towards RFC release
*   Reference platform progress

Talked about progress towards next release

*   Grant to merge current comments before end of week
*   Will circulate pdf copy for review
*   V0.6 release next week.
*   Bill thinks we should have a rationale section --- but probably not in the document proper
    *   Could be added as a side document
    *   Should link to Alex's argument as to why UEFI (Embedded world paper)
        *   Alex to post link to mailing list

Regarding conformance

	Bill will draft something, but will not block release to wait for it.

	U-Boot is running SCT… not really useful to comment on it yet.

Alex would like to talk about what devicetree compatibility actually means.

*   Thinking about using a 'ebbr' tag to indicate that a devicetree is stable and any device using it will continue to boot.
*   Rob's concern about moving things from unstable to stable
