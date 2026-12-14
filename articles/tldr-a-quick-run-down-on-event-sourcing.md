---
layout: article
title: "TL;DR: A Quick Run Down on Event Sourcing"
date: 2022-12-15
tag: "Architecture"
archive_url: "https://web.archive.org/web/20230128043921/https://frogslayer.com/blog/tldr-a-quick-run-down-on-event-sourcing/"
permalink: /articles/tldr-a-quick-run-down-on-event-sourcing/
---

For the tl;dr on Event Sourcing, scroll to the end. For the slightly longer version, continue…

When I first learned about Event Sourcing, I was totally lost. Granted, I was a brand-new, not yet coffee-addicted developer straight out of college without any practical, real-world experience. All I knew how to do was create an abstract class and sort a linked list, so when I was assigned an event sourced project, it took me a bit to get comfortable with the pattern. Two years later, I have seen what Event Sourcing is capable of and can confidently say I would use it again.

## What is Event Sourcing?

Event Sourcing is a programming pattern that keeps an accurate record of changes to the system rather than the current state itself. These changes are stored as “events” that can be used to build a read model that will present the current state to the user.

Think about it like this: a system for a bank can show the current balance of a bank account (the current state) and every transaction taken to get there (the events). The bank’s system can always determine the current balance from a list of transactions, but not vice-versa. In an event sourced system, the preservation of the events is more important than the current state, as the current state can always be rebuilt from the events.

## Event Sourcing & CQRS

I also found the CQRS pattern (Command Query Responsibility Segregation) when learning about Event Sourcing. CQRS uses separate operations to read from (“query”) and write to (“command”) the specified data store. This could be as simple as using different service methods to perform these operations. CQRS is a pattern separating reads and writes, while Event Sourcing is a pattern involving how the updates are applied. These patterns complement each other, but are distinct.

Event Sourcing and CQRS interact when the commands are processed and translated into events, then they are applied (“projected”) to create the most up-to-date version of the read model that can be queried. Understanding this “event lifecycle” left my head spinning, which was the precursor to drawing some diagrams for a colleague like the one below.

![Event Sourcing](https://web.archive.org/web/2023im_/https://frogslayer.com/wp-content/uploads/2023/01/event-sourcing-CQRS-event-lifecycle-diagram.png)

## The Advantages of Event Sourcing

### Built-in Audit Trail & Offline Concurrency Conflict Resolution

Given the right problem space, Event Sourcing can be a solution to issues that seem unrelated. One of the most significant advantages of this pattern is the built-in paper trail, which is an audit log of every action taken since the system’s initialization. Event Sourcing also provides a way to handle concurrency issues involving invalid data updates. For example, you have two offline systems queuing updates for when the system comes back online. This is possible by resolving conflicts as the updates are translated into events, as seen in the figure below. Normally, an audit log would not present an immediate solution for offline conflict resolution.

![event sourcing diagram](https://web.archive.org/web/2023im_/https://frogslayer.com/wp-content/uploads/2023/01/event-sourcing-audit-log-diagram.png)
