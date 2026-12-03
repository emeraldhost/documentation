---
slug: "about-dns-records"
language: "en"
title: "DNS records"
description: "DNS stands for \"Domain Name System\" and is a system that is used to convert domain names such as \"www.emerald.game\" into IP addresses such as \"169.254.169.254\"."
tags: []
date: "2023-10-15"
visibility: "public"
updated: "2026-12-03"
cta: "domain"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "DNS Records"
sort: 5
related: ["domains/nis2-domain-verification", "domains/manage-dns-records"]
---

## What are DNS records?

DNS stands for "Domain Name System" and is a system that is used to convert domain names such as `www.emerald.game` into IP addresses such as `169.254.169.254`. DNS records are special information stored in a DNS server that enables this conversion. They contain various pieces of information that help a computer or other device connect to a specific server or website.

A DNS record consists of a type, a name, a value and a TTL:

- The **type** sets what kind of information the record holds, e.g. `A` for an IPv4 address.
- The **name** says which domain name the record applies to. `@` stands for the domain itself, e.g. `emerald.game`, `www` for `www.emerald.game`.
- The **value** is what the record points to. For an A record this is an IP address such as `169.254.169.254`, for other types e.g. a hostname or a text.
- The **TTL** (time to live) tells other servers how many seconds they may remember the record before asking again.

## Types of DNS records

At EmeraldHost you can create these types for your domain:

- A records: These assign an IPv4 address value to a domain.
- AAAA records: These assign an IPv6 address value to a domain.
- CNAME records: These assign a different domain name to a domain as an alias. A CNAME is not allowed for the domain itself (`@`).
- ALIAS records: These work like a CNAME, but are also allowed for the domain itself (`@`).
- MX records: These assign a mail server to a domain name. The priority sets which mail server is used first: the lower the number, the sooner.
- TXT records: These can be used for various purposes, such as storing SPF or DKIM information for email authentication or verifying your domain with another service.
- SRV records: These are used to provide information about the available services and servers of a particular domain name, e.g. on which port a Minecraft or TeamSpeak server runs.
- NS records: These delegate a subdomain to other nameservers.
- PTR records: These point from a name to a hostname (reverse record).
- CAA records: These set which certificate authorities may issue SSL certificates for your domain.

At EmeraldHost, TTL values from `300` (5 minutes) to `604800` (7 days) are allowed. When you create a record, `3600` (1 hour) is prefilled.

Overall, DNS records are an important component of the internet as they allow devices to communicate with each other without us having to memorize complicated IP addresses. Without DNS records, it would be very difficult for us humans to visit websites or send emails.

## DNS records at EmeraldHost

To learn how to create, edit and delete DNS records for your domain at EmeraldHost, see [Manage DNS records](/tutorials/domains/manage-dns-records). If you want to connect a game server, root server or TeamSpeak server to your domain, **Connect Server** creates the records you need for you, see [Connect a server to your domain](/tutorials/domains/connect-server-to-domain).

> [!NOTE]
> The DNS records you maintain at EmeraldHost only apply while your domain uses our nameservers. If you have entered your own nameservers, you maintain your DNS records with the provider of those nameservers. Learn more in [Change nameservers and set up DNSSEC](/tutorials/domains/change-nameservers-and-dnssec).
