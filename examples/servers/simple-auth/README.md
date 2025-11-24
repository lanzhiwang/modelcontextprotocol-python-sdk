# MCP OAuth Authentication Demo
MCP OAuth 身份验证演示

This example demonstrates OAuth 2.0 authentication with the Model Context Protocol using **separate Authorization Server (AS) and Resource Server (RS)** to comply with the new RFC 9728 specification.
本示例演示了使用模型上下文协议的 OAuth 2.0 身份验证, 采用单独的授权服务器 (AS) 和资源服务器 (RS) 以符合新的 RFC 9728 规范.

---

## Running the Servers
运行服务器

### Step 1: Start Authorization Server
步骤 1: 启动授权服务器

```bash
# Navigate to the simple-auth directory
cd examples/servers/simple-auth

tree -a .
.
├── README.md
├── mcp_simple_auth
│   ├── __init__.py
│   ├── __main__.py
│   ├── auth_server.py
│   ├── legacy_as_server.py
│   ├── server.py
│   ├── simple_auth_provider.py
│   └── token_verifier.py
└── pyproject.toml

2 directories, 9 files

# Start Authorization Server on port 9000
uv run mcp-simple-auth-as --port=9000
```

**What it provides:**
它提供的功能:

- OAuth 2.0 flows (registration, authorization, token exchange)
  OAuth 2.0 流程(注册、授权、令牌交换)

- Simple credential-based authentication (no external provider needed)
  简单的基于凭证的身份验证(无需外部提供商)

- Token introspection endpoint for Resource Servers (`/introspect`)
  资源服务器的令牌自省端点( /introspect )

---

### Step 2: Start Resource Server (MCP Server)
步骤 2: 启动资源服务器(MCP 服务器)

```bash
# In another terminal, navigate to the simple-auth directory
cd examples/servers/simple-auth

# Start Resource Server on port 8001, connected to Authorization Server
uv run mcp-simple-auth-rs --port=8001 --auth-server=http://localhost:9000  --transport=streamable-http

# With RFC 8707 strict resource validation (recommended for production)
uv run mcp-simple-auth-rs --port=8001 --auth-server=http://localhost:9000  --transport=streamable-http --oauth-strict

```

### Step 3: Test with Client
步骤 3: 与客户进行测试

```bash
cd examples/clients/simple-auth-client
# Start client with streamable HTTP
MCP_SERVER_PORT=8001 MCP_TRANSPORT_TYPE=streamable-http uv run mcp-simple-auth-client
```

## How It Works
工作原理

### RFC 9728 Discovery
RFC 9728 发现

**Client → Resource Server:**
客户端 → 资源服务器:

```bash
curl http://localhost:8001/.well-known/oauth-protected-resource
```

```json
{
  "resource": "http://localhost:8001",
  "authorization_servers": ["http://localhost:9000"]
}
```

**Client → Authorization Server:**
客户端 → 授权服务器:

```bash
curl http://localhost:9000/.well-known/oauth-authorization-server
```

```json
{
  "issuer": "http://localhost:9000",
  "authorization_endpoint": "http://localhost:9000/authorize",
  "token_endpoint": "http://localhost:9000/token"
}
```

## Legacy MCP Server as Authorization Server (Backwards Compatibility)
传统 MCP 服务器作为授权服务器(向后兼容)

For backwards compatibility with older MCP implementations, a legacy server is provided that acts as an Authorization Server (following the old spec where MCP servers could optionally provide OAuth):
为了向后兼容旧版 MCP 实现, 提供了一个旧版服务器作为授权服务器(遵循旧规范, 其中 MCP 服务器可以选择提供 OAuth):

### Running the Legacy Server
运行旧版服务器

```bash
# Start legacy authorization server on port 8002
uv run mcp-simple-auth-legacy --port=8002
```

**Differences from the new architecture:**
与新架构的不同之处:

- **MCP server acts as AS:** The MCP server itself provides OAuth endpoints (old spec behavior)
  MCP 服务器充当 AS: MCP 服务器本身提供 OAuth 端点(旧规范行为)

- **No separate RS:** The server handles both authentication and MCP tools
  没有单独的 RS: 服务器同时处理身份验证和 MCP 工具.

- **Local token validation:** Tokens are validated internally without introspection
  本地令牌验证: 令牌在内部进行验证, 无需内省.

- **No RFC 9728 support:** Does not provide `/.well-known/oauth-protected-resource`
  不支持 RFC 9728: 不提供 /.well-known/oauth-protected-resource

- **Direct OAuth discovery:** OAuth metadata is at the MCP server's URL
  直接 OAuth 发现: OAuth 元数据位于 MCP 服务器的 URL 中.

### Testing with Legacy Server

```bash
# Test with client (will automatically fall back to legacy discovery)
cd examples/clients/simple-auth-client
MCP_SERVER_PORT=8002 MCP_TRANSPORT_TYPE=streamable-http uv run mcp-simple-auth-client
```

The client will:
客户将:

1. Try RFC 9728 discovery at `/.well-known/oauth-protected-resource` (404 on legacy server)
   尝试在 /.well-known/oauth-protected-resource 处使用 RFC 9728 进行发现(旧版服务器显示 404 错误)

2. Fall back to direct OAuth discovery at `/.well-known/oauth-authorization-server`
   回退到 /.well-known/oauth-authorization-server 处的直接 OAuth 发现

3. Complete authentication with the MCP server acting as its own AS
   使用 MCP 服务器作为其自身的 AS 完成身份验证

This ensures existing MCP servers (which could optionally act as Authorization Servers under the old spec) continue to work while the ecosystem transitions to the new architecture where MCP servers are Resource Servers only.
这样可以确保现有的 MCP 服务器(根据旧规范, 这些服务器可以选择充当授权服务器)在生态系统过渡到仅作为资源服务器的新架构时继续工作.

## Manual Testing
手动测试

### Test Discovery
测试发现

```bash
# Test Resource Server discovery endpoint (new architecture)
curl -v http://localhost:8001/.well-known/oauth-protected-resource

# Test Authorization Server metadata
curl -v http://localhost:9000/.well-known/oauth-authorization-server
```

### Test Token Introspection
测试令牌内省

```bash
# After getting a token through OAuth flow:
curl -X POST http://localhost:9000/introspect \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "token=your_access_token"
```

