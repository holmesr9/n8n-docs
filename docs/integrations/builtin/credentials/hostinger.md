---
title: Hostinger credentials
description: Documentation for the Hostinger credentials. Use these credentials to authenticate Hostinger in n8n, a workflow automation platform.
contentType: [integration, reference]
priority: medium
---

# Hostinger credentials

You can use these credentials to authenticate the following nodes:

- [Hostinger](/integrations/builtin/app-nodes/n8n-nodes-base.hostinger.md)

## Supported authentication methods

- API token

## Related resources

Refer to [Hostinger's API documentation](https://developers.hostinger.com) for more information about the service.

## Using API token

To configure this credential, you'll need a [Hostinger account](https://hpanel.hostinger.com) and:

- An **API Token**

To generate an API token:

1. Log in to [hPanel](https://hpanel.hostinger.com).
2. Click your profile icon in the top-right corner and select **Profile**.
3. Open the [**API**](https://hpanel.hostinger.com/profile/api) tab.
4. Select **Generate new token**.
5. Enter a **Token name** and choose an **Expiration date**.
6. Select **Generate** and copy the token that appears.
7. Enter this token as the **API Token** in your n8n credential.

/// warning | Store your token securely
The token is only displayed once. Store it in a secure location before closing the dialog.
///

Refer to [Hostinger's API documentation](https://developers.hostinger.com) for more information about authenticating to the service.
