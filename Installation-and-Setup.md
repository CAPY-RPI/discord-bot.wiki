# Installation and Setup Guide

This guide will help you set up the `capy-discord` bot locally for development or deployment.

## Prerequisites

Ensure you have the following installed on your system:

-   **Python 3.13+**: The project requires Python 3.13.
-   **uv**: A fast Python package installer and resolver.
    -   **macOS**: `brew install uv`
    -   **Windows**: `winget install astral-sh.uv`
-   **Docker** (Optional): Required if you plan to build and run the bot in a container.
-   **Git**: Version control system.

## 1. Clone the Repository

```bash
git clone https://github.com/CApy-RPI/discord-bot.git
cd capy-discord
```

## 2. Creating a Discord Bot

To run the bot locally, you need to create your own Discord Application and Bot via the Developer Portal.

1.  Go to the [Discord Developer Portal](https://discord.com/developers/applications).
2.  Click **"New Application"** and give it a name (e.g., `Capy Dev`).
3.  Navigate to the **"Bot"** tab in the left sidebar.
4.  **Reset/Copy Token**: Click "Reset Token" (if you don't see it) and then **Copy** the token. **Save this somewhere safe; you will need it for your `.env` file.**
5.  **Privileged Gateway Intents**: Scroll down on the Bot page and enable the following:
    -   `Presence Intent`
    -   `Server Members Intent`
    -   `Message Content Intent` (Crucial for reading commands)
6.  **Invite the Bot**:
    -   Go to the **"OAuth2"** -> **"URL Generator"** tab.
    -   Select scopes: `bot`, `applications.commands`.
    -   Select bot permissions: `Administrator` (for development) or specific permissions like `Send Messages`, `Manage Messages`, etc.
    -   Copy the generated URL and paste it into your browser to invite the bot to your test server.

## 3. Environment Configuration

The application uses `pydantic-settings` to manage configuration. You need to create a `.env` file in the root directory to store your secrets. Check out .env.example and retrieve the required keys from your project lead.

1.  Create a file named `.env` in the project root.
2.  Add your custom bot token:

```env
# Required
TOKEN=your_copied_discord_bot_token_here

# Optional (Defaults shown)
PREFIX=/
LOG_LEVEL=20  # 10=DEBUG, 20=INFO, 30=WARNING, 40=ERROR, 50=CRITICAL
```

## 4. Local Installation

We use `uv` for dependency management.

1.  **Sync dependencies**: This will create a virtual environment (`.venv`) and install all required packages (including dev dependencies).

    ```bash
    uv sync
    ```

2.  **Activate the virtual environment** (Optional but recommended for terminal usage):

    -   **macOS/Linux**:
        ```bash
        source .venv/bin/activate
        ```
    -   **Windows**:
        ```powershell
        .venv\Scripts\activate
        ```

## 5. Running the Bot

We use `taskipy` to manage common scripts. You can run these commands using `uv run task <command>` or just `task <command>` if your virtual environment is active.

### Run Locally

To start the bot on your local machine:

```bash
uv run task start
```

### Run with Docker

If you prefer to run the bot in an isolated container:

1.  **Build the image**:
    ```bash
    uv run task build
    ```
    *Equivalent to: `docker build -t capy-discord .`*

2.  **Run the container**:
    ```bash
    uv run task run
    ```
    *Equivalent to: `docker run -it --rm capy-discord`*

3.  **Development Mode (Docker)**:
    Runs the container with the local `bot` directory mounted, allowing live code changes to be reflected (if auto-reload is enabled or for manual restarts).
    ```bash
    uv run task dev
    ```

## 6. Development Workflow

### Linting and Formatting

The project uses `ruff` for linting and formatting. We also use `pre-commit` hooks.

To run linting and ensure your code meets the standards:

```bash
uv run task lint
```
*This will install pre-commit hooks (if not already installed) and run ruff on all files.*

### Testing

We use `pytest` for testing.

-   **Run all tests**:
    ```bash
    uv run task test
    ```

-   **Re-run failed tests**:
    ```bash
    uv run task retest
    ```

-   **Run tests with coverage**:
    ```bash
    uv run task testcov
    ```
    *This generates a coverage report and checks if it meets the minimum threshold.*

## Project Structure Overview

-   `capy_discord/`: Main application source code.
    -   `exts/`: Discord bot extensions/cogs.
    -   `utils/`: Utility functions.
-   `tests/`: Test suite mirroring the source structure.
-   `pyproject.toml`: Project configuration and dependency definitions.
-   `Dockerfile`: Multi-stage Docker build configuration.
