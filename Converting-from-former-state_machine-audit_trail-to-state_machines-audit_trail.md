This gem is a breaking change (mostly configuration) from [wvanbergen/state_machine-audit_trail/](https://github.com/wvanbergen/state_machine-audit_trail/)

There are several updates/changes, but mostly in name only:

1. converted to use state_machines namespace
1. refactored some naming and options:
    * store_audit_trail is now audit_trail
    * option - `:to` is now `:class`
    * option - `:initial` is an enhancement
    * option - `:context_to_log` is now `:context`
1. improved the readme
1. dropped support for all old versions
1. updated rspec to 3 syntax
