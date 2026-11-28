# DWEXP001: Remote messaging is experimental

**Kind:** Experimental API

## What it means

Remote messaging (`Deedwork.Messaging.Http` delivery, `Deedwork.Messaging.RabbitMq`, remote recipients and senders): the contract can still change

## Example

`<NoWarn>$(NoWarn);DWEXP001</NoWarn>` in the project that uses remote messaging

## What to do

Opt in with `<NoWarn>$(NoWarn);DWEXP001</NoWarn>`; expect changes on upgrade

## Read more

[Sending: recipients and transport](https://deedwork.github.io/messaging#sending-recipients-and-transport)

[All rules](/rules/)
