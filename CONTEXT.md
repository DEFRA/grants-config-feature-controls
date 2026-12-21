# grants-config-feature-controls

Feature control definitions that provide a means to configure the platform via hot-switchable configuration values.

## Language

**Feature control**
A control that determines a single value that can be set per environment, and changed at run time via a UI for proliferation across the platform
_Avoid_: Flag, Toggle, Switch

**Scope-map / value per scope**
A feature control value expressed as an object keyed by scope, always with a mandatory `default`. The broker resolves the value per read: an allowed consumer gets its own scope's value, or falls back to `default`. A scalar value is equivalent to `{ default: <scalar> }`.
