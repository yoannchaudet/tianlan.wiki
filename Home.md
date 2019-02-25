Welcome to **tiānlán**, a simple deployment system for [Microsoft Azure](https://azure.microsoft.com/en-us/).

⚠ This project is a work in progress.

## Overview

Infrastructure is easy to get wrong. One minute you are managing a couple virtual machines, the next you are dealing with
100-node clusters, DNS zones, secrets all over the place and a multi-geo architecture.

Write services that scale, tianlan will try to organize the way you deploy things.

The three pillars this project embraces:

1. keep it simple
2. do not repeat yourself
3. automate all the things (unless going againt 1.)

## Concepts

An **environment** is a top-level container for other things and global resources (DNS zones, CDN, etc.). A service will
typically have at least two environments, a test/development one and a production one.

A **stamp** is a local deployment of a service living in an environment. If your service is mono-region, you will
likely have only one stamp. If not, you probably want one stamp per region you deploy into. If your service is really
large, you might have multiple stamps in a given region.

Environments and stamps are declared in a manifest file. The manifest describes what to deploy and where (not how). Note
that in a given manifest, all environments and all stamps are identical. They are likely to have different
configurations but they will deploy the same resources. If your test environments has a DNS zone, your production
environment will have one as well. Tianlan does not treat a production environment any different than a test one.