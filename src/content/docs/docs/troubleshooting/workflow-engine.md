---
title: Troubleshooting
description: Common issues and solutions for Bifrost
---

This guide covers common issues you might encounter with Bifrost.

## Workflow Not Discovered

**Symptom**: Workflow doesn't appear in UI or API

### Check 1: Decorator Applied

```python
# ✅ Correct
from bifrost import workflow

@workflow
async def my_workflow(name: str):
    """Do something useful."""
    return {"success": True}

# ❌ Wrong: No decorator
async def my_workflow(name: str):
    pass

# ❌ Wrong: Not async
@workflow
def my_workflow(name: str):  # Should be async def
    pass
```

### Check 2: Function Registered

Saving a `.py` file does not add it to the platform, and a leading underscore in the filename makes no difference. Each decorated function must be registered once from the Code Editor's CodeLens, the CLI, or `POST /api/workflows/register`:

```bash
bifrost workflows register --path workflows/my_workflow.py --function-name my_workflow
```

Only `.py` paths can be registered.

### Check 3: Check API Logs

```bash
docker compose logs api | grep -i error
docker compose logs api | grep -i import
```

Look for syntax errors or import failures.

## Workflow Execution Fails

**Symptom**: Workflow executes but returns error

### Check Error Message

Common errors and fixes:

```
❌ "TypeError: missing required argument"
   Fix: Form didn't pass all required parameters

❌ "ImportError: cannot import name..."
   Fix: Check your imports are correct

❌ "Execution timed out after <timeout>s" (TimeoutError)
   Fix: Increase the workflow timeout in the workflow settings or API
```

### Use Proper Error Handling

```python
from bifrost import workflow
import logging

logger = logging.getLogger(__name__)

@workflow
async def my_workflow(email: str):
    """Example with error handling."""
    try:
        result = await some_api_call(email)
        return {"success": True, "data": result}
    except Exception as e:
        logger.error(f"API call failed: {e}")
        return {"success": False, "error": str(e)}
```

## Timeout Issues

**Symptom**: "Execution timed out after ...s" or a `TimeoutError`

### Increase Timeout

```python
@workflow
async def long_running_task():
    """Takes a while to complete."""
    pass
```

### Optimize with Parallel Execution

```python
import asyncio

@workflow
async def import_users(users: list):
    """Import users in parallel."""
    # ❌ Slow: One at a time
    # for user in users:
    #     await create_user(user)

    # ✅ Fast: Parallel
    tasks = [create_user(user) for user in users]
    await asyncio.gather(*tasks)
```

## Data Provider Issues

**Symptom**: Dropdown in form is empty

### Check Return Format

```python
from bifrost import data_provider

# ✅ Correct format
@data_provider(name="get_departments", description="List departments")
async def get_departments():
    return [
        {"label": "Engineering", "value": "eng"},
        {"label": "Sales", "value": "sales"}
    ]

# ❌ Wrong: Not list of dicts
@data_provider(name="get_departments", description="List departments")
async def get_departments():
    return ["Engineering", "Sales"]  # Missing label/value
```

### Check for Exceptions

A data provider that raises an exception fails the field's options request, so the form shows an error under that field instead of choices. Add logging:

```python
@data_provider(name="get_users", description="List users")
async def get_users():
    try:
        users = await fetch_users()
        return [{"label": u["name"], "value": u["id"]} for u in users]
    except Exception as e:
        logger.error(f"Failed to fetch users: {e}")
        return []
```

## Service Health

### Check All Services Running

```bash
docker compose ps
```

Every long-running service should show `Up`. The `init` container is one-shot: it runs migrations and exits with code 0, which is expected.

### Check API Health

The API's health endpoint is `/health` on port 8000, which is not published to the host in the default stack. Query it inside the `api` container:

```bash
docker compose exec api curl -f http://localhost:8000/health
```

### View Logs

```bash
# All services
docker compose logs -f

# Specific service
docker compose logs -f api
docker compose logs -f worker
```

## Port Conflicts

Check if ports are in use:

```bash
lsof -i :3000   # Client
lsof -i :5432   # PostgreSQL
lsof -i :6379   # Redis
lsof -i :8333   # SeaweedFS
```

## Fresh Start

If things are really broken, reset everything:

```bash
docker compose down -v  # Remove volumes
docker compose up       # Start fresh
```

This will delete all data and start with a clean database.

## Getting Help

- **GitHub Issues**: [github.com/gobifrost/bifrost/issues](https://github.com/gobifrost/bifrost/issues)
- **Execution Logs**: **History** page (Workspace → History) → click an execution
- **Add Logging**: Use Python's `logging` module throughout your workflows
