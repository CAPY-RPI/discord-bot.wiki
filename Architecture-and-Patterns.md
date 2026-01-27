# Architecture and Patterns

This document describes the architectural decisions and coding patterns used in `capy-discord` to ensure a consistent and scalable codebase.

## 1. Directory Structure & Conventions

We follow a flexible modular structure within `capy_discord/exts/`.

### Cog Guidelines
1.  **Naming**: Cogs are named based on their primary function (e.g., `ping`, `profile`).
2.  **Simple Cogs**: Place single-file cogs directly in `exts/` or a grouping subdirectory.
3.  **Complex Cogs**: Features requiring helpers or schemas get their own directory (e.g., `exts/profile/`).
    *   The main file shares the directory's name (`profile.py`).
    *   Non-cog helpers (schemas, views, etc.) **must** be prefixed with an underscore (e.g., `_schemas.py`) to prevent the extension loader from reading them.
4.  **Grouping**: Use directories like `exts/tools/` to group similar simple cogs.
5.  **Setup**: All cogs must define a `def setup(bot):` function.

```text
capy_discord/
├── exts/
│   ├── guild.py            # Simple Cog
│   ├── tools/              # Grouping for similar cogs
│   │   ├── ping.py
│   │   └── sync.py
│   ├── profile/            # Complex Cog (Directory)
│   │   ├── profile.py      # Main Cog File
│   │   └── _schemas.py     # Helper (ignored by loader)
│   └── __init__.py
├── ui/
│   ├── forms.py            # Model-driven UI (Pydantic forms)
│   ├── modal.py            # Base UI components
│   └── ...
└── bot.py
```

## 2. Model-Driven UI (`ModelModal`)

To keep business logic separate from Discord UI boilerplate, we use **Pydantic Models** to drive our forms (Modals).

### How it works
1.  **Define a Schema**: Create a Pydantic `BaseModel` with your fields, labels, and validation rules.
    *   **Note**: Discord modals are limited to a **maximum of 5 fields**.
2.  **Launch the Modal**: Use `ModelModal(MySchema, callback=...)`.
3.  **Automatic Handling**:
    *   **Generation**: UI inputs are created automatically from your Pydantic fields.
    *   **Validation**: When the user submits, the input is validated against the Pydantic schema.
    *   **Retry Loop**: If validation fails, an ephemeral message is sent with a "Fix Errors" button. Clicking it re-opens the modal with the user's previous input pre-filled.

### Example

```python
class MySchema(BaseModel):
    name: str = Field(title="Your Name", max_length=50)
    age: int = Field(title="Age", ge=18)

# In your Cog
async def edit(self, interaction):
    modal = ModelModal(MySchema, callback=self.on_success, title="My Form")
    await interaction.response.send_modal(modal)
```

## 3. Command Patterns

### Action Choices (CRUD)
For commands managing a single resource (like `/profile`), use a single top-level command with a choice parameter.

```python
@app_commands.choices(action=[
    Choice(name="create", value="create"),
    Choice(name="show", value="show"),
    # ...
])
```

### Group Cogs
For complex features with multiple sub-functions, use `commands.GroupCog`.

## 4. Time and Timezones

**Always use `zoneinfo.ZoneInfo`** for timezone-aware datetimes.

*   **Internal/DB storage**: Use `UTC`.
*   **Method**: `datetime.now(ZoneInfo("UTC"))`.

## 5. Error Handling & Tracing

We use a global `on_tree_error` handler in `bot.py` to ensure that even unhandled exceptions in slash commands are logged with the correct module's name (e.g., `capy_discord.exts.social.profile`) instead of the generic Discord logger. This allows for better debugging without needing `try/except` blocks in every command.
