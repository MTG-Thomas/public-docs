---
title: Forms Troubleshooting
description: Common form issues
---

## Form Not Loading

### Check 1: API Running

```bash
curl http://localhost:3000/api/version
```

The API's health endpoints (`/health`, `/health/ready`) are on port 8000 inside the API container; Docker Compose does not publish that port to the host.

### Check 2: Permissions

- You must have access to the form: `forms.read`, or `forms.readbasic` with a form access level that includes you (Role-based forms require one of the form's assigned roles; **Everyone except external users** excludes external users even when signed in)
- The form's organization must be within your reach (for example, your own organization, or Global for a global form)
- The form must be enabled; disabled forms do not load
- The Website Embed's Public Access (Share Form → Website Embed → Public Access) requires the form to be published; changes to the form's capabilities pause the embed until they are reviewed again

### Check 3: Browser Console

Open Developer Tools (F12) → Console tab and look for errors.

## Dropdown Empty

If a dropdown field shows no options:

### Check Data Provider Exists

The data provider referenced by the field must exist, be an active data provider workflow, and return options.

### Check Data Provider Format

```python
from bifrost import data_provider

# ✅ Correct format
@data_provider(name="get_options", description="Get options")
async def get_options():
    return [
        {"label": "Option 1", "value": "opt1"},
        {"label": "Option 2", "value": "opt2"}
    ]

# ❌ Wrong format
@data_provider(name="get_options", description="Get options")
async def get_options():
    return ["Option 1", "Option 2"]  # Plain strings are skipped: each option needs a "value" entry
```

## Form Submission Fails

### Check 1: Required Fields

All fields marked with red asterisk (*) must have values.

### Check 2: Validation

Field values must pass validation rules (e.g., valid email format).

### Check 3: Workflow Exists

The workflow the form executes must exist and be discoverable.

## Field Not Appearing

### Check Visibility Rules

Fields can be hidden by a visibility expression, which is evaluated against:
- Other field values (`context.field`)
- URL query parameters allowed by the form (`context.query`)
- Results from the form's launch workflow (`context.workflow`), such as permission flags the workflow returns

Check the field's visibility expression in the form builder.

## See Also

- [Creating Forms](/docs/getting-started/creating-forms)
- [Visibility Rules](/docs/how-to-guides/forms/visibility-rules)
- [Data Providers](/docs/core-concepts/discovery-system)
