# Rust Slurm MCP

### Model Context Protocol (MCP) Server for Slurm Workload Manager

**Bringing AI-powered interaction to High-Performance Computing (HPC) clusters.**

Rust Slurm MCP is an MCP server developed in Rust that connects AI assistants and intelligent agents to HPC environments managed by [Slurm Workload Manager](https://slurm.schedmd.com/).

Through the Slurm REST API (`slurmrestd`), the project provides a standardized interface for AI applications to interact with cluster information, monitor workloads, and understand computing resources.

The goal is to make HPC infrastructure more accessible through natural language interfaces. AI assistants can retrieve and interpret information about jobs, nodes, partitions, licenses, and cluster health using MCP Tools, while MCP Skills provide specialized instructions and workflows that help agents understand how and when to use those tools.

---

## 🚀 Overview

Managing HPC environments often requires specialized knowledge of Linux, Slurm commands, scheduling policies, and cluster infrastructure.

Rust Slurm MCP introduces a bridge between traditional HPC administration and AI-powered tools.

By implementing the Model Context Protocol (MCP), the server allows compatible AI applications to communicate with Slurm through structured tools rather than executing shell commands directly on the cluster. It also exposes specialized Skills, giving AI agents reusable domain knowledge and task-oriented instructions for working with Slurm environments.

The server supports two communication transports:

- **STDIO:** Local communication between an AI application and the MCP server.
- **Streamable HTTP:** Remote communication through an HTTP endpoint, allowing multiple AI applications to connect to a centralized MCP server.

### How it works

```text
+-----------------------------+
|        AI Applications      |
|                             |
| Claude / DeepSeek / Agents  |
+--------------+--------------+
               |
               | MCP Protocol
               |
       +-------+-------+
       |               |
       v               v
+-------------+  +------------------+
|    STDIO    |  |  Streamable HTTP |
|   Local     |  |     Remote       |
+------+------+  +--------+---------+
       |                  |
       +--------+---------+
                |
                v
+-----------------------------+
|       Rust Slurm MCP        |
|                             |
|       MCP Server (Rust)     |
|                             |
|  +-----------------------+  |
|  |      MCP Tools        |  |
|  +-----------------------+  |
|  |      MCP Skills       |  |
|  +-----------------------+  |
|  |    Slurm REST Client  |  |
|  +-----------------------+  |
|  |  Authentication      |  |
|  +-----------------------+  |
+--------------+--------------+
               |
               | HTTP / REST API
               |
+--------------v--------------+
|          slurmrestd         |
|                             |
|        Slurm REST API       |
+--------------+--------------+
               |
               v
+-----------------------------+
|         HPC Cluster         |
|                             |
|  Nodes / Jobs / Partitions  |
|  Resources / Licenses       |
+-----------------------------+
```

---

## ✨ Key Features

- **Written in Rust:** Built with Rust for performance, reliability, and memory safety.
- **Model Context Protocol:** Exposes Slurm functionality through the MCP standard.
- **MCP Skills:** Provides specialized instructions and reusable knowledge for AI agents working with Slurm.
- **Skill Discovery and Retrieval:** Makes available Skills discoverable and their `SKILL.md` instructions retrievable through the MCP Skills interface.
- **Tool and Skill Integration:** Combines executable MCP Tools with contextual guidance so agents can select and use cluster operations more effectively.
- **Multiple Transports:** Supports STDIO and Streamable HTTP communication.
- **Slurm REST API Integration:** Communicates with Slurm through `slurmrestd`.
- **Remote MCP Access:** Allows AI clients to connect to a centralized MCP server.
- **Token Authentication:** Protects remote MCP connections using Bearer token authentication.
- **Parallelized Operations:** Executes independent operations concurrently to improve efficiency.
- **Structured Data:** Returns structured information that AI assistants can interpret.
- **HPC Oriented:** Designed specifically for environments running Slurm.
- **Read-oriented Architecture:** Focuses on cluster visibility, monitoring, and information retrieval rather than executing administrative operations.

---

## 🛠️ Available MCP Tools

Rust Slurm MCP provides tools for retrieving information about Slurm clusters.

| Tool | Description |
|---|---|
| `get_cluster_health` | Retrieve an overview of cluster health and resource status. |
| `get_jobs` | Retrieve jobs with filters such as state, partition, and user. |
| `get_job` | Retrieve detailed information about a specific job. |
| `get_nodes` | Retrieve information about cluster nodes. |
| `get_node` | Retrieve detailed information about a specific node. |
| `get_partitions` | Retrieve available Slurm partitions. |
| `get_licenses` | Retrieve Slurm license information. |
| `get_diag` | Retrieve Slurm controller diagnostic information. |

These tools allow AI assistants to query cluster information through structured MCP requests. MCP Skills complement these operations with reusable instructions and Slurm-specific workflows.

### Example interactions

**Cluster Monitoring**

> Give me an overview of the cluster health.

> How many compute nodes are currently available?

**Job Monitoring**

> Show me all running jobs in the cluster.

> How many jobs are currently pending?

> Show me the details of job 12345.

**Node Monitoring**

> Which compute nodes are currently unavailable?

> Show me the status of all cluster nodes.

**Partition Information**

> What partitions are available in this cluster?

**License Monitoring**

> Show me the licenses currently configured in Slurm.

The AI assistant interprets the request and invokes the appropriate MCP tools to retrieve information from the cluster.

---

## 🧠 MCP Skills

Rust Slurm MCP supports MCP Skills in addition to its existing MCP Tools.

While Tools provide executable operations for retrieving information from Slurm, Skills provide the agent with specialized instructions, domain knowledge, and task-oriented workflows. Together, they help AI assistants understand the available capabilities and apply them appropriately when interacting with an HPC cluster.

### Tools vs. Skills

| Capability | Purpose |
|---|---|
| **MCP Tools** | Execute structured operations, such as retrieving jobs, nodes, partitions, licenses, and cluster diagnostics. |
| **MCP Skills** | Provide reusable instructions and domain-specific guidance that help an AI agent plan and perform Slurm-related tasks. |

Skills do not replace Tools. They complement them: a Skill can explain the steps and considerations for a task, while the agent uses the relevant MCP Tools to obtain live information from the cluster.

### Skill organization

Skills are organized as directories containing a `SKILL.md` file. For example:

```text
skills/
├── cluster-monitoring/
│   └── SKILL.md
├── job-management/
│   └── SKILL.md
├── node-diagnostics/
│   └── SKILL.md
└── partition-management/
    └── SKILL.md
```

Each Skill directory contains the instructions associated with that capability. The directory names and topics above are illustrative; deployments can organize Skills according to their operational procedures.

### Skill discovery and retrieval

The server uses the RMCP Skill Catalog implementation to expose the Skills available in its configured Skills directory. Compatible MCP clients can discover the available Skills and retrieve their `SKILL.md` content through the MCP Skills interface.

At a high level, the interaction works as follows:

1. The MCP client discovers the Skills exposed by Rust Slurm MCP.
2. The AI agent retrieves the instructions relevant to the user's request.
3. The agent interprets the Skill and determines which Slurm operations are needed.
4. The agent invokes the corresponding MCP Tools.
5. The agent uses the returned cluster data to formulate its response.

The Skills catalog and the MCP Tools are provided by the same Rust Slurm MCP server. Skills are therefore available through the configured MCP connection; they are not a separate Slurm REST API service.

**Client compatibility:** Skills discovery and retrieval require an MCP client that supports the MCP Skills interface. MCP clients that only support Tools can continue using the existing Slurm Tools, but will not automatically consume the Skill instructions.

### Example use cases

- **Cluster monitoring:** Guide an agent through checking node availability, job states, and overall cluster health.
- **Job analysis:** Provide instructions for interpreting pending and running jobs and their scheduling context.
- **Node diagnostics:** Guide the agent in examining node states and identifying relevant diagnostic information.
- **Partition guidance:** Explain how to inspect partitions and interpret their configuration and availability.


---

## 🔐 Authentication

Rust Slurm MCP uses two separate authentication mechanisms.

### 1. Slurm REST API Authentication

Communication with `slurmrestd` uses the Slurm authentication headers:

```http
X-SLURM-USER-NAME: username
X-SLURM-USER-TOKEN: token
```

The credentials are configured through environment variables:

```env
SLURM_API_URL=http://localhost:6820
SLURM_USER=your_slurm_user
SLURM_TOKEN=your_slurm_token
```

The Slurm REST API must be configured and accessible to the MCP server.

### 2. MCP Server Authentication

When using Streamable HTTP, Rust Slurm MCP supports an additional authentication layer based on Bearer tokens.

Clients must provide the following HTTP header:

```http
Authorization: Bearer YOUR_MCP_SERVER_TOKEN
```

Configure the token through the environment variable:

```env
MCP_SERVER_TOKEN=your_secure_mcp_token
MCP_ALLOWED_HOSTS=localhost,127.0.0.1,SEU_IP_PUBLICO:8000,seu-dominio.com
```

This mechanism restricts access to the MCP endpoint to clients possessing the configured token.

**Security recommendations:**

- Use a strong, randomly generated authentication token.
- Never commit `.env` files to version control.
- Restrict access to configuration files.
- Use HTTPS when exposing the HTTP endpoint outside a trusted network.
- Use appropriately restricted Slurm accounts and follow your organization's credential-management policies.

---

## 📦 Installation

Rust Slurm MCP is distributed as precompiled executable binaries.

You do not need Rust or Cargo installed to run the server.

### Available distributions

| Platform | Architecture | Status |
|---|---|---|
| Linux | x86_64 | Available |
| Linux | aarch64 (ARM64) | Available |

### Download

Visit the project's GitHub Releases:

**https://github.com/ptarcode/rust_slurm_mcp/releases**

Download the appropriate archive for your Linux architecture.

Extract the downloaded archive:

```bash
tar -xzf slurm-mcp-v1.2.3-linux-x86_64.tar.gz
```

Make the binary executable:

```bash
chmod +x slurm-mcp
```

The executable can now be configured and started.

---

## ⚙️ Configuration

The MCP server requires access to a running Slurm REST API (`slurmrestd`).

Configuration is managed through a `.env` file located in the same directory as the executable.

### Environment Configuration

Create a `.env` file:

```bash
touch .env
```

Add the following configuration:

```env
# Slurm REST API
SLURM_API_URL=http://localhost:6820
SLURM_USER=your_slurm_user
SLURM_TOKEN=your_slurm_token

# MCP Server Authentication
MCP_SERVER_TOKEN=your_secure_mcp_token

# Allowed HTTP Hosts
MCP_ALLOWED_HOSTS=localhost,127.0.0.1,SEU_IP_PUBLICO:8000,seu-dominio.com

```

Replace the example values with your Slurm REST API endpoint and authentication credentials.

**Important:**

- Keep the `.env` file in the same directory as the executable.
- Do not commit your `.env` file to version control.
- Protect your authentication tokens and restrict access to the configuration file.
- The MCP server token is required for authenticated Streamable HTTP connections.

---

## 🔌 MCP Transports

Rust Slurm MCP supports two transport modes.

### STDIO Transport

STDIO is intended for local integrations where the AI application launches the MCP server as a subprocess.

Example:

```bash
./slurm-mcp
```

The MCP client communicates with the server through standard input and output.

This transport is suitable for local installations and desktop AI applications.

### Streamable HTTP Transport

Streamable HTTP allows the MCP server to run as an independent service, accessible through an HTTP endpoint.

The default deployment used by the project exposes the MCP endpoint at:

```text
http://SERVER_ADDRESS:8000/mcp
```

Clients connect using the Streamable HTTP transport and authenticate through the HTTP Authorization header.

Example:

```http
POST /mcp HTTP/1.1
Host: SERVER_ADDRESS:8000
Authorization: Bearer YOUR_MCP_SERVER_TOKEN
Content-Type: application/json
```

This architecture allows multiple compatible AI applications to connect to the same centralized Slurm MCP service.

For production deployments, HTTPS through a reverse proxy such as Nginx is recommended.

---

## 🤖 DeepSeek / Harness Desktop Integration

Rust Slurm MCP can be integrated with DeepSeek-compatible MCP clients, including Harness Desktop.

Harness supports both local STDIO servers and remote Streamable HTTP servers.

### Option 1: Local STDIO Integration

Add the following configuration to your MCP client:

```yaml
- id: mcp-slurm
  name: '@deepseek-ai/dsh-mcp-client'
  config:
    serverName: slurm
    transport: stdio
    command: /path/to/slurm-mcp
    env: {}
    toolCallTimeoutMs: 60000
```

Replace `/path/to/slurm-mcp` with the absolute path to your executable.

Make sure the `.env` file is accessible in the executable's working directory.

### Option 2: Remote Streamable HTTP Integration

For remote deployments, configure the MCP client to connect to the HTTP endpoint:

```yaml
- id: mcp-slurm
  name: '@deepseek-ai/dsh-mcp-client'
  config:
    serverName: slurm
    transport: streamable-http
    url: http://SERVER_ADDRESS:8000/mcp
    headers:
      Authorization: !!js '`Bearer ${process.env.MCP_SERVER_TOKEN}`'
    toolCallTimeoutMs: 60000
```

Set the authentication token in the Harness environment file:

```env
MCP_SERVER_TOKEN=your_secure_mcp_token
```

For Harness Desktop, the environment file is located at:

```text
~/.dsh/.env
```

Replace `SERVER_ADDRESS` with the address of your MCP server.

Once configured, Harness can connect to Rust Slurm MCP and discover its available MCP capabilities. It can invoke the Slurm Tools; when the client version supports the MCP Skills interface, it can also discover and retrieve the server's Skills to use their instructions alongside those Tools.

---

## 🤖 Claude Desktop Integration

Rust Slurm MCP can be integrated with [Claude Desktop](https://claude.com/download) using the Model Context Protocol and STDIO transport.

### 1. Locate the MCP Configuration File

Claude Desktop uses a JSON configuration file to register local MCP servers.

| Operating System | Configuration Path |
|---|---|
| Linux | `~/.config/Claude/claude_desktop_config.json` |
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |

### 2. Configure the MCP Server

Open `claude_desktop_config.json` and add:

```json
{
  "mcpServers": {
    "slurm": {
      "command": "/path/to/slurm-mcp",
      "args": [],
      "env": {
        "SLURM_API_URL": "http://localhost:6820",
        "SLURM_USER": "your_slurm_user",
        "SLURM_TOKEN": "your_slurm_token"
      }
    }
  }
}
```

Replace `/path/to/slurm-mcp` with the absolute path to your executable.

### 3. Set Executable Permissions

```bash
chmod +x /path/to/slurm-mcp
```

### 4. Restart Claude Desktop

After saving the configuration:

1. Completely close Claude Desktop.
2. Open Claude Desktop again.
3. Navigate to the available MCP tools.
4. Verify that the `slurm` server is connected.

### 5. Test the Integration

Try asking Claude:

> Give me an overview of the cluster health.

> Show me all running jobs.

> Which compute nodes are currently unavailable?

> List all available Slurm partitions.

Claude will discover and invoke the corresponding Rust Slurm MCP tools.

For additional information, visit the [Model Context Protocol documentation](https://modelcontextprotocol.io/docs/develop/connect-local-servers).

---

## 📋 Requirements

- Linux operating system.
- Accessible Slurm REST API (`slurmrestd`).
- Valid Slurm authentication credentials.
- Compatible MCP client.
- An MCP client with Skills support to discover and retrieve the server-provided Skill instructions.
- Network connectivity between the MCP server and Slurm REST API.

For Streamable HTTP deployments, clients must also provide the configured MCP authentication token.

Rust and Cargo are not required on the target machine.

---

## 🔒 Checksums

Release archives include a `SHA256SUMS` file to verify file integrity.

Verify downloaded archives using:

```bash
sha256sum -c SHA256SUMS
```

---

## 🎯 Project Vision

The long-term vision is to explore how AI and HPC infrastructure can work together.

Rust Slurm MCP aims to provide an integration layer that allows AI assistants to understand and interact with complex computing environments through standardized interfaces.

Potential applications include:

- AI-assisted HPC cluster monitoring.
- Intelligent workload analysis.
- Natural language interfaces for Slurm.
- Research infrastructure observability.
- Integration with AI agents and automation platforms.
- Centralized MCP services for HPC environments.

The project is also an exploration of the Rust ecosystem, asynchronous programming, MCP architecture, and modern approaches to HPC infrastructure management.

---

## 📌 Versioning

Current version: **1.2.3**

This project follows Semantic Versioning.

All releases are available on the GitHub Releases page:

https://github.com/ptarcode/rust_slurm_mcp/releases

---

## 📄 License

Rust Slurm MCP is proprietary software.

Free usage is permitted under the terms of the [Proprietary Software License](LICENSE).

Redistribution, modification, and resale are prohibited.

---

## 🐛 Feedback and Issues

Found a bug or have a suggestion?

Please open an issue in the GitHub repository:

https://github.com/ptarcode/rust_slurm_mcp/issues

---

**Developed with Rust.**

**Rust Slurm MCP — Bringing AI-powered interaction to HPC infrastructure.**
