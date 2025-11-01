# Running the MCP Server in Docker

This guide explains how to run the MCP server in a Docker container and mount your local Jules credentials.

## Prerequisites

- Docker installed on your system.
- You have already authenticated with the Jules CLI.

## Building the Docker Image

1. Open a terminal and navigate to the `mcp-server` directory.
2. Build the Docker image by running the following command:

   ```bash
   docker build -t jules-mcp-server .
   ```

## Running the Docker Container

To run the MCP server in a Docker container, you need to mount your Jules credentials directory from your local machine into the container. The Jules credentials are typically stored in the `~/.config/jules` directory.

Run the following command to start the Docker container and mount your credentials:

```bash
docker run -i --rm -v ~/.config/jules:/root/.config/jules jules-mcp-server
```

### Command Explanation

- `docker run`: The command to run a Docker container.
- `-i`: Runs the container in interactive mode, which is required for the `StdioServerTransport` to work correctly.
- `--rm`: Automatically removes the container when it exits.
- `-v ~/.config/jules:/root/.config/jules`: This mounts your local Jules credentials directory (`~/.config/jules`) to the corresponding directory in the container's home directory (`/root/.config/jules`).
- `jules-mcp-server`: The name of the Docker image to run.
