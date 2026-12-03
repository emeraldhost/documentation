---
slug: "about-dns-records"
language: "en"
title: "DNS records"
description: "DNS stands for \"Domain Name System\" and is a system that is used to convert domain names such as \"www.emerald.game\" into IP addresses such as \"169.254.169.254\"."
tags: []
date: "2023-10-15"
visibility: "public"
updated: "2026-12-01"
cta: "domain"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "DNS-Records"
sort: 5
related: ["domains/nis2-domain-verification", "domains/manage-dns-records"]
---

## What are DNS records?

DNS stands for "Domain Name System" and is a system that is used to convert domain names such as `www.emerald.game` into IP addresses such as "169.254.169.254". DNS records are special information stored in a DNS server that enables this conversion. They contain various pieces of information that help a computer or other device connect to a specific server or website.

A DNS record usually consists of a name and a value. The name is the domain name to which the entry applies, such as `www.emerald.game`. The value is the corresponding IP address to which this domain name is to be resolved.

There are different types of DNS records, including:

- A records: These assign an IPv4 address value to a domain.
- AAAA records: These assign an IPv6 address value to a domain.
- MX records: These assign a mail server to a domain name.
- CNAME entries: These assign a different domain name to a domain as an alias.
- TXT records: These can be used for various purposes, such as storing SPF information for email authentication.
- SRV records: These are used to provide information about the available services and servers of a particular domain name.

Overall, DNS records are an important component of the internet as they allow devices to communicate with each other without us having to memorize complicated IP addresses. Without DNS records, it would be very difficult for us humans to visit websites or send emails.

To learn how to create, edit and delete DNS records for your domain at EmeraldHost, see [Manage DNS records](/tutorials/domains/manage-dns-records).
