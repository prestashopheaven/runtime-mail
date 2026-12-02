# Changelog

The version is the one of the monorepo `mono-runtime-communication`.

## 1.1.0

- `ModuleMail` takes an optional reply address and name (`replyToEmail`, `replyToName`, checked like the other values);
  `ModuleMailer` passes them to `Mail::send()`. Without them nothing changes.

## 1.0.0 - 2026-11-16

- First version.
