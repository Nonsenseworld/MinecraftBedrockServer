# Minecraft Bedrock Server for Dokploy

This repository contains a simple setup to run a Minecraft Bedrock server using [Dokploy](https://dokploy.com/).

## Prerequisites

- A VPS with Dokploy installed.
- A GitHub account.

## How to Deploy

1.  **Fork or Clone** this repository to your own GitHub account.
2.  **Log in to your Dokploy Dashboard**.
3.  **Create a New Application**:
    - Go to your Project.
    - Click "Create Service" -> "Application".
    - Name it (e.g., `minecraft-bedrock`).
4.  **Configure Source**:
    - Select **Git** as the source.
    - Connect your GitHub account and select the repository `Nonsenseworld/MinecraftBedrockServer`.
    - Branch: `main` (or master).
5.  **Build Settings**:
    - **Build Type**: Select `Docker Compose`.
    - **Docker Compose Path**: `./docker-compose.yml` (default).
6.  **Environment Variables** (Optional):
    - You can override server settings by adding Environment Variables in the Dokploy "Environment" tab:
        - `SERVER_NAME`: Name of your server.
        - `GAMEMODE`: `survival`, `creative`, or `adventure`.
        - `DIFFICULTY`: `peaceful`, `easy`, `normal`, or `hard`.
        - See [itzg/minecraft-bedrock-server documentation](https://github.com/itzg/docker-minecraft-bedrock-server) for all available options.
7.  **Deploy**:
    - Click **Deploy**.

## Accessing the Server

Once deployed, your server will be available at your VPS IP address on port `19132` (UDP).

- **Server Address**: `YOUR_VPS_IP`
- **Port**: `19132`

## Data Persistence

The server data (worlds, config) is stored in the `data/` directory, which is mapped to a volume in `docker-compose.yml`. This ensures your world is saved even if the container restarts. Note that `data/` is ignored by git to prevent uploading your world to GitHub.
