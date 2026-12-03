---
slug: "nis2-domain-verification"
language: "en"
title: "NIS2 – Domain Owner Verification"
description: "Why your domain has to be verified under NIS2 and how to complete the confirmation"
tags: []
date: "2026-07-28"
visibility: "public"
updated: "2026-12-01"
cta: "domain"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "NIS2 – Domain Owner Verification"
sort: 10
related: ["domains/about-dns-records", "domains/manage-domain-contacts"]
---

Since the EU directive **NIS2** came into force, the contact details of domain owners have to be verified. You will receive a one-time email with a confirmation link that you need to click. If you do not confirm in time, your domain will be temporarily **deactivated** – but it will **not be deleted** and is reactivated automatically once you confirm.

## What is NIS2 and why does it affect my domain?

NIS2 is a European Union directive intended to strengthen cybersecurity in Europe. One part of it concerns domains: registries and domain providers (registrars) are required to keep **accurate and verified data** about domain owners.

For you as a customer this means: the email address stored as the owner contact for your domain must be demonstrably reachable. That is exactly what the owner verification checks.

We handle domains through our registrar **InterNetX**. The verification email is therefore sent via their system, and the confirmation link points to the domain `domain-robot.org`.

> [!NOTE]
> The verification is a legal requirement and cannot be opted out of or skipped. It is free of charge for you.

## Who is affected?

The verification affects **all domains** – regardless of:

- the **extension** (e.g. `.de`, `.com`, `.net`, `.eu`)
- the **term** of your domain
- the **registration date** (both new and existing domains)

You only have to confirm the stored email address **once** – not with every renewal.

> [!NOTE]
> **Several domains?**\
> The confirmation applies to **all of your domains** that have this email address stored as the owner contact. So you only need to do it once and do not have to repeat it for each domain.
>
> Still keep an eye on the **deadlines**: they can differ from domain to domain. Confirm as early as possible so that none of your domains runs into its deadline.

> [!TIP]
> Check in advance whether the email address stored for your domain is still up to date and reachable for you. The verification email is only sent to this address.

## Note in your dashboard

If a confirmation is pending for a domain, you also see it in your dashboard:

- In the domain list, the status shows **Confirmation required**, or **Switched off** once the deadline has passed.
- In the domain's dashboard, the note **Domain owner confirmation required** appears at the top with the deadline and the days left. After the deadline it reads **This domain is switched off**.

The note also names the sender and subject of the verification email, when it was last sent to the domain contact and whether a delivery failed. In that case, check the email address stored as the domain contact. To learn how to change domain contacts, see [Manage domain contacts](/tutorials/domains/manage-domain-contacts).

### Resend the verification email

If you can no longer find the email, request it again right in the note:

1. **Open the dashboard**\
   In the dashboard, open the **Domain** tab and click the affected domain.

2. **Request the email**\
   Click **Resend confirmation email** in the note. The registrar then sends the email again to the address of the owner contact.

   !["Domain owner confirmation required" notice in the domain management with the deadline, the sender and subject of the e-mail and the "Resend confirmation email" button highlighted](images/01-hinweis-bestaetigung-erforderlich.en.webp)

This also works if the domain has already been switched off or has expired. Your team role needs the **Open Domain** permission for it. One email covers all domains that have the same contact stored. After sending, you can only request another email for this contact after 15 minutes, and the button is hidden until then.

## How to complete the verification

1. **Open your mailbox**\
   Open the mailbox of the email address stored as the owner contact for your domain (e.g. `your-email@emerald.game`).

2. **Find the email**\
   Look for the verification email from `do-not-reply@domain-robot.org`. The subject line can vary and may appear in English or German – for example:

   ```text
   emerald.game - Owner Verification
   emerald.game - Inhaber-Verifizierung
   Action required – Domain owner verification
   Handlungsbedarf – Verifizierung des Domaininhabers
   ```

   It is therefore best to search by **sender** rather than by subject. Also check your **spam** or **junk folder** – such messages often end up there.

3. **Verify authenticity**\
   Make sure the email is genuine. You will find the characteristics in the section [How do I know the email is genuine?](#how-do-i-know-the-email-is-genuine).

4. **Open the link**\
   Click the confirmation link in the email. It takes you to a page on `domain-robot.org`.

5. **Complete the confirmation**\
   Confirm your contact details there. You will then receive a confirmation that the verification was successful.

> [!WARNING]
> Complete the confirmation within the deadline stated as a date in the email (e.g. `DD.MM.YYYY`). After that, your domain is deactivated automatically.
>
> The deadline can **differ from domain to domain**. So do not rely on a fixed period – check the email instead. If you have several domains, it is best to confirm right after receiving the first email, which covers all of your domains.

## How do I know the email is genuine?

Because such emails are often mistaken for phishing, here are the key characteristics of a **genuine** verification email:

- **The sender is `do-not-reply@domain-robot.org`.**
- **The link points to `domain-robot.org`.** This is the system of our registrar InterNetX. Hover over the link (without clicking) to see the target in your email program.
- **Your specific domain is named** (e.g. `emerald.game`) – depending on the subject line variant, only inside the email itself.
- **Payment details are never requested** – no credit card, bank details or PayPal access.
- **You are never asked for a password** – neither your EmeraldHost password nor any other credentials.
- **There is no file attachment** for you to open.

> [!CAUTION]
> **Beware of phishing**\
> If a supposed verification email asks you for **payment details**, **passwords** or an **immediate payment**, it is not our email. In that case, do not click any links and contact our support.

> [!NOTE]
> **Unsure?**\
> When in doubt, do not click anything and contact our [support](https://emeraldhost.de/en/support). We will check for you whether a verification is actually pending for your domain.

## What happens if I miss the deadline?

If the verification is not completed in time, the domain is **deactivated**. This means:

- Your website and the associated email addresses are **no longer reachable**.
- However, the domain **remains registered** and **is not deleted**. You will not lose it, and it will not be given to anyone else.

Here is how to get your domain back online:

1. **Complete the verification**\
   Confirm your contact details using the link in the verification email. If you can no longer find the email, click **Resend confirmation email** in the domain's dashboard, as described in the section [Resend the verification email](#resend-the-verification-email).

2. **Wait for automatic reactivation**\
   After a successful confirmation, the domain is reactivated automatically. You do not need to do anything else.

> [!NOTE]
> **Domain still not reachable?**\
> After reactivation it can take up to **24 hours** until your domain is reachable everywhere again. This is due to DNS caching at internet providers worldwide. In most cases it is much faster.

## Contacting support

Contact our [support](https://emeraldhost.de/en/support) if:

- your stored **data is incomplete** or no longer up to date,
- you have **not received a verification email**,
- the **confirmation link has expired** or does not work,
- **Resend confirmation email** does not get you a **new verification link**,
- you are **unsure** whether an email is genuine,
- your domain has been **deactivated** and you need help reactivating it.

So that we can help you quickly, please provide:

- the affected **domain** (e.g. `emerald.game`)
- the stored **email address** (e.g. `your-email@emerald.game`)
