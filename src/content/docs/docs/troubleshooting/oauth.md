---
title: OAuth Troubleshooting
description: Common OAuth connection issues
---

## Connection Not Working

### Check 1: OAuth Connection Configured

Verify the OAuth connection exists:

-   Go to **Integrations** in the sidebar and open the integration
-   Check that the OAuth status shows **Connected**

### Check 2: Token Expired

Bifrost automatically refreshes tokens, but if a token is rejected before its stated expiry (common with providers like Pax8), you can refresh it programmatically:

```python
from bifrost import integrations

integration = await integrations.get("Pax8")
await integration.oauth.refresh()  # fetch fresh token
```

If the refresh token itself has expired:

1. Open the OAuth status control on the integration and select **Connect default** (or **Reconnect default**)
2. Sign in and consent again to get a fresh token

### Check 3: Scopes Correct

Ensure the OAuth app has the required scopes/permissions for your API calls.

## Using OAuth in Workflows

```python
from bifrost import workflow, integrations
import aiohttp

@workflow
async def call_graph_api():
    """Example Microsoft Graph API call."""
    integration = await integrations.get("Microsoft")
    if not integration or not integration.oauth or not integration.oauth.access_token:
        return {"error": "Microsoft Graph OAuth not configured"}

    headers = {"Authorization": f"Bearer {integration.oauth.access_token}"}

    async with aiohttp.ClientSession() as session:
        async with session.get(
            "https://graph.microsoft.com/v1.0/me",
            headers=headers
        ) as resp:
            return await resp.json()
```

## Common Errors

| Error                                           | Cause                                                | Fix                                                             |
| ----------------------------------------------- | ---------------------------------------------------- | --------------------------------------------------------------- |
| "OAuth not configured or access token missing" | Integration has no OAuth connection or access token | Set up the OAuth connection on the integration, then connect it |
| 401 Unauthorized                                | Token expired or wrong scopes                        | Call `integration.oauth.refresh()`, or re-authorize             |
| "Token refresh failed"                         | Refresh token revoked or expired                     | Reconnect the integration (Connect default / Reconnect default) |

## See Also

-   [OAuth Integration Guide](/docs/getting-started/integrations)
-   [Microsoft Graph Guide](/docs/how-to-guides/integrations/microsoft-graph)
