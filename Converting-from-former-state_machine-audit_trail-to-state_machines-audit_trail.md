This gem is a breaking change (mostly configuration) from [wvanbergen/state_machine-audit_trail/](https://github.com/wvanbergen/state_machine-audit_trail/)

Aside from the slight gem name change to `state_machines-audit_trail` (notice the _s_) with some different dependencies and setup noted in the [README](https://github.com/state-machines/state_machines-audit_trail), there are several updates/changes, but mostly in name only:

1. converted to use `state_machines` namespace (note the _s_)
1. refactored some naming and options:
    * `store_audit_trail` is now `audit_trail`
    * option - `:to` is now `:class`
    * option - `:initial` is an enhancement
    * option - `:context_to_log` is now `:context`
1. dropped support for all old versions
1. updated rspec to 3 syntax
1. added `namespace` field to each `StateTransition` table, if using ActiveRecord your schema will need to be modified with an appropriate migration
