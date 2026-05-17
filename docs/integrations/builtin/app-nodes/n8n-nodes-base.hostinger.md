---
title: Hostinger node documentation
description: Learn how to use the Hostinger node in n8n. Follow technical documentation to integrate Hostinger node into your workflows.
contentType: [integration, reference]
---

# Hostinger node

Use the Hostinger node to automate work in [Hostinger](https://www.hostinger.com/) and integrate Hostinger with other applications. n8n has built-in support for a wide range of Hostinger features, including managing VPS instances, domains, DNS records, web hosting, billing subscriptions, and email marketing contacts.

On this page, you'll find a list of operations the Hostinger node supports and links to more resources.

/// note | Credentials
Refer to [Hostinger credentials](/integrations/builtin/credentials/hostinger.md) for guidance on setting up authentication.
///

--8<-- "_snippets/integrations/builtin/app-nodes/ai-tools.md"

## Operations

* **Billing**
    * Cancel service
    * Create order
    * Get catalog item
    * List catalog items
    * List subscriptions
    * Set auto-renewal
* **DNS**
    * Get records
    * Get snapshot
    * Restore snapshot
    * Update records
* **Domain**
    * Create WHOIS profile
    * Delete WHOIS profile
    * Get WHOIS profile
    * List portfolio
    * Lock domain
    * Purchase domain
    * Set nameservers
    * Set privacy protection
    * Unlock domain
* **Hosting**
    * Create website
    * Get datacenter list
    * Get free subdomain
    * List websites
* **VPS**
    * Configure nameservers
    * Create snapshot
    * Create virtual machine
    * Delete snapshot
    * Get snapshot
    * Get virtual machine
    * List virtual machines
    * Set PTR record

## Templates and examples

<!-- see https://www.notion.so/n8n/Pull-in-templates-for-the-integrations-pages-37c716837b804d30a33b47475f6e3780 -->
[[ templatesWidget(page.title, 'hostinger') ]]

## Related resources

Refer to [Hostinger's API documentation](https://developers.hostinger.com) for more information about the service.

--8<-- "_snippets/integrations/builtin/app-nodes/operation-not-supported.md"
