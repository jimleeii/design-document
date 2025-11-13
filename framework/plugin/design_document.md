# Plugin Framework Design Document
**Based on Model Context Protocol (MCP) C# SDK**  
**Target Framework: .NET 9.0+**  
**Version: 1.0**  
**Date: November 11, 2025**

---

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [Architecture Overview](#architecture-overview)
3. [Core Components](#core-components)
4. [Protocol Implementation](#protocol-implementation)
5. [Transport Mechanisms](#transport-mechanisms)
6. [Server Components](#server-components)
7. [Client Components](#client-components)
8. [Capabilities System](#capabilities-system)
9. [Plugin Management](#plugin-management)
10. [Functions Reference](#functions-reference)
11. [Implementation Examples](#implementation-examples)
12. [Best Practices](#best-practices)

---

## Executive Summary

This design document outlines a plugin framework based on the Model Context Protocol (MCP) C# SDK from https://github.com/modelcontextprotocol/csharp-sdk. The framework provides a robust, extensible architecture for building plugin systems that support tools, resources, prompts, and real-time communication between clients and servers.

### Key Features
- **Bidirectional JSON-RPC Communication**: Full support for requests, responses, notifications, and streaming
- **Multiple Transport Options**: STDIO, HTTP (SSE), Streamable HTTP, and custom streams
- **Extensible Plugin System**: Tools, Resources, Prompts, and Custom Handlers
- **Dependency Injection**: Native .NET DI integration
- **ASP.NET Core Integration**: HTTP-based servers with authentication and authorization
- **Type-Safe API**: Strong typing with JSON schema validation

---

## Architecture Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client Application                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │   McpClient  │  │  Transport   │  │  Capabilities │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ JSON-RPC over Transport
                              │
┌─────────────────────────────────────────────────────────────────┐
│                        Server Application                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │   McpServer  │  │   Handlers   │  │  Collections  │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
│  ┌──────────────────────────────────────────────────┐          │
│  │  Tools │ Resources │ Prompts │ Completion │ Logging │       │
│  └──────────────────────────────────────────────────┘          │
└─────────────────────────────────────────────────────────────────┘
```

### Core Packages

1. **ModelContextProtocol.Core** - Low-level protocol implementation
2. **ModelContextProtocol** - Hosting and dependency injection extensions
3. **ModelContextProtocol.AspNetCore** - HTTP server capabilities

---

## Core Components

### 1. McpServer

**Namespace**: `ModelContextProtocol.Server`

The main server class that manages protocol communication and plugin execution.

#### Key Properties
- `ServerCapabilities` - Advertised server capabilities
- `ClientCapabilities` - Capabilities supported by connected client
- `ServerOptions` - Configuration options
- `SessionId` - Unique session identifier

#### Key Methods
```csharp
// Creation
public static McpServer Create(ITransport transport, McpServerOptions options, ILoggerFactory? loggerFactory = null)

// Lifecycle
public Task RunAsync(CancellationToken cancellationToken = default)
public ValueTask DisposeAsync()

// Communication
public Task<TResponse> SendRequestAsync<TRequest, TResponse>(string method, TRequest? parameters, CancellationToken cancellationToken = default)
public Task SendNotificationAsync<TParams>(string method, TParams? parameters, CancellationToken cancellationToken = default)

// Sampling (LLM interaction)
public Task<CreateMessageResult> SampleAsync(CreateMessageRequestParams request, CancellationToken cancellationToken = default)
public IChatClient AsSamplingChatClient()
```

### 2. McpClient

**Namespace**: `ModelContextProtocol.Client`

Client for connecting to MCP servers.

#### Key Methods
```csharp
// Creation
public static Task<McpClient> CreateAsync(IClientTransport transport, McpClientOptions? options = null, CancellationToken cancellationToken = default)

// Tool Operations
public Task<IList<McpClientTool>> ListToolsAsync(CancellationToken cancellationToken = default)
public Task<CallToolResult> CallToolAsync(string toolName, IDictionary<string, object?>? arguments = null, CancellationToken cancellationToken = default)

// Resource Operations
public Task<IList<Resource>> ListResourcesAsync(CancellationToken cancellationToken = default)
public Task<IList<ResourceTemplate>> ListResourceTemplatesAsync(CancellationToken cancellationToken = default)
public Task<ReadResourceResult> ReadResourceAsync(string uri, CancellationToken cancellationToken = default)

// Prompt Operations
public Task<IList<Prompt>> ListPromptsAsync(CancellationToken cancellationToken = default)
public Task<GetPromptResult> GetPromptAsync(string name, IDictionary<string, string?>? arguments = null, CancellationToken cancellationToken = default)

// Sampling
public Task<CreateMessageResult> SampleAsync(IList<ChatMessage> messages, ChatOptions? options = null, CancellationToken cancellationToken = default)
```

### 3. McpServerOptions

**Namespace**: `ModelContextProtocol.Server`

Configuration class for server behavior.

#### Properties
```csharp
// Server Identity
public Implementation? ServerInfo { get; set; }
public ServerCapabilities? Capabilities { get; set; }
public string? ServerInstructions { get; set; }

// Protocol Configuration
public string? ProtocolVersion { get; set; }

// Request Handling
public McpServerHandlers Handlers { get; set; }
public McpServerFilters Filters { get; }

// Collections
public McpServerPrimitiveCollection<McpServerTool>? ToolCollection { get; set; }
public McpServerResourceCollection? ResourceCollection { get; set; }
public McpServerPrimitiveCollection<McpServerPrompt>? PromptCollection { get; set; }

// Lifecycle
public bool ScopeRequests { get; set; } // true = create DI scope per request
public Implementation? KnownClientInfo { get; set; }
```

### 4. McpServerHandlers

**Namespace**: `ModelContextProtocol.Server`

Delegate-based request handlers.

#### Handler Types
```csharp
// Tools
public McpRequestHandler<ListToolsRequestParams, ListToolsResult>? ListToolsHandler { get; set; }
public McpRequestHandler<CallToolRequestParams, CallToolResult>? CallToolHandler { get; set; }

// Resources
public McpRequestHandler<ListResourcesRequestParams, ListResourcesResult>? ListResourcesHandler { get; set; }
public McpRequestHandler<ListResourceTemplatesRequestParams, ListResourceTemplatesResult>? ListResourceTemplatesHandler { get; set; }
public McpRequestHandler<ReadResourceRequestParams, ReadResourceResult>? ReadResourceHandler { get; set; }
public McpRequestHandler<SubscribeRequestParams, EmptyResult>? SubscribeToResourcesHandler { get; set; }
public McpRequestHandler<UnsubscribeRequestParams, EmptyResult>? UnsubscribeFromResourcesHandler { get; set; }

// Prompts
public McpRequestHandler<ListPromptsRequestParams, ListPromptsResult>? ListPromptsHandler { get; set; }
public McpRequestHandler<GetPromptRequestParams, GetPromptResult>? GetPromptHandler { get; set; }

// Completion
public McpRequestHandler<CompleteRequestParams, CompleteResult>? CompleteHandler { get; set; }

// Logging
public McpRequestHandler<SetLevelRequestParams, EmptyResult>? SetLoggingLevelHandler { get; set; }

// Notifications
public IEnumerable<KeyValuePair<string, Func<JsonRpcNotification, CancellationToken, ValueTask>>>? NotificationHandlers { get; set; }
```

---

## Protocol Implementation

### JSON-RPC Message Types

#### 1. JsonRpcRequest
```csharp
public class JsonRpcRequest : JsonRpcMessage
{
    public required string Method { get; set; }
    public object? Params { get; set; }
    public required JsonElement Id { get; set; }
}
```

#### 2. JsonRpcResponse
```csharp
public class JsonRpcResponse : JsonRpcMessage
{
    public required JsonElement Id { get; set; }
    public JsonElement? Result { get; set; }
}
```

#### 3. JsonRpcError
```csharp
public class JsonRpcError : JsonRpcMessage
{
    public required JsonElement Id { get; set; }
    public required ErrorData Error { get; set; }
}
```

#### 4. JsonRpcNotification
```csharp
public class JsonRpcNotification : JsonRpcMessage
{
    public required string Method { get; set; }
    public object? Params { get; set; }
}
```

### Request Methods (Constants)

```csharp
public static class RequestMethods
{
    // Initialization
    public const string Initialize = "initialize";
    public const string Initialized = "initialized";
    public const string Ping = "ping";

    // Tools
    public const string ToolsList = "tools/list";
    public const string ToolsCall = "tools/call";

    // Resources
    public const string ResourcesList = "resources/list";
    public const string ResourcesTemplatesList = "resources/templates/list";
    public const string ResourcesRead = "resources/read";
    public const string ResourcesSubscribe = "resources/subscribe";
    public const string ResourcesUnsubscribe = "resources/unsubscribe";

    // Prompts
    public const string PromptsList = "prompts/list";
    public const string PromptsGet = "prompts/get";

    // Completion
    public const string CompletionComplete = "completion/complete";

    // Logging
    public const string LoggingSetLevel = "logging/setLevel";

    // Sampling
    public const string SamplingCreateMessage = "sampling/createMessage";

    // Roots
    public const string RootsList = "roots/list";
}
```

---

## Transport Mechanisms

### ITransport Interface

```csharp
public interface ITransport : IAsyncDisposable
{
    string? SessionId { get; }
    ChannelReader<JsonRpcMessage> MessageReader { get; }
    Task SendMessageAsync(JsonRpcMessage message, CancellationToken cancellationToken = default);
}
```

### Transport Implementations

#### 1. StdioServerTransport
For process-based communication via standard input/output.

```csharp
public sealed class StdioServerTransport : StreamServerTransport
{
    public StdioServerTransport(string serverName, ILoggerFactory? loggerFactory = null)
    public StdioServerTransport(McpServerOptions serverOptions, ILoggerFactory? loggerFactory = null)
}
```

**Use Case**: Command-line tools, local MCP servers launched as child processes

#### 2. StreamServerTransport
Generic stream-based transport.

```csharp
public class StreamServerTransport : TransportBase
{
    public StreamServerTransport(Stream inputStream, Stream outputStream, string serverName, ILoggerFactory? loggerFactory = null)
}
```

**Use Case**: Custom streams, network sockets, named pipes

#### 3. SseResponseStreamTransport
Server-Sent Events (SSE) for server-to-client streaming.

```csharp
public sealed class SseResponseStreamTransport : ITransport
{
    public SseResponseStreamTransport(Stream sseResponseStream, string? messageEndpoint = "/message", string? sessionId = null)
    public Task RunAsync(CancellationToken cancellationToken = default)
    public Task OnMessageReceivedAsync(JsonRpcMessage message, CancellationToken cancellationToken = default)
}
```

**Use Case**: HTTP-based streaming, real-time updates

#### 4. StreamableHttpServerTransport
HTTP-based bidirectional streaming.

```csharp
public sealed class StreamableHttpServerTransport : ITransport
{
    // Optimized for HTTP/2+ with full duplex communication
}
```

**Use Case**: Modern HTTP servers, cloud-based deployments

### Client Transports

#### StdioClientTransport
```csharp
public sealed class StdioClientTransport : IClientTransport
{
    public StdioClientTransport(StdioClientTransportOptions options, ILoggerFactory? loggerFactory = null)
    public Task<ITransport> ConnectAsync(CancellationToken cancellationToken = default)
}
```

#### HttpClientTransport
```csharp
public sealed class HttpClientTransport : IClientTransport
{
    public HttpClientTransport(HttpClientTransportOptions options, HttpClient? httpClient = null, ILoggerFactory? loggerFactory = null)
    public Task<ITransport> ConnectAsync(CancellationToken cancellationToken = default)
}
```

---

## Server Components

### Plugin Types

#### 1. Tools (McpServerTool)

Tools are executable functions that can be invoked by clients.

**Creation Methods**:
```csharp
// From Delegate
public static McpServerTool Create(Delegate method, McpServerToolCreateOptions? options = null)

// From MethodInfo
public static McpServerTool Create(MethodInfo method, object? target, McpServerToolCreateOptions? options = null)

// From AIFunction
public static McpServerTool Create(AIFunction function, McpServerToolCreateOptions? options = null)
```

**Attribute-Based Registration**:
```csharp
[McpServerToolType]
public static class MyTools
{
    [McpServerTool, Description("Echoes the message back")]
    public static string Echo(string message) => $"Echo: {message}";
    
    [McpServerTool, Description("Gets current weather")]
    public static async Task<string> GetWeather(
        [Description("City name")] string city,
        HttpClient httpClient,
        CancellationToken cancellationToken)
    {
        // Implementation
    }
}
```

**Tool Options**:
```csharp
public class McpServerToolCreateOptions
{
    public string? Name { get; set; }
    public string? Description { get; set; }
    public JsonElement? InputSchema { get; set; }
    public JsonElement? OutputSchema { get; set; }
    public JsonObject? Meta { get; set; }
    public IList<object>? Metadata { get; set; }
    public JsonSerializerOptions? SerializerOptions { get; set; }
}
```

#### 2. Resources (McpServerResource)

Resources are data sources that can be read by clients.

**Creation Methods**:
```csharp
// Static Resource
public static McpServerResource Create(Delegate method, McpServerResourceCreateOptions? options = null)

// Template Resource (URI templates with parameters)
public static McpServerResource Create(MethodInfo method, McpServerResourceCreateOptions? options = null)
```

**Attribute-Based Registration**:
```csharp
[McpServerResourceType]
public static class FileResources
{
    [McpServerResource, Description("Read file content")]
    public static string ReadFile([Description("File path")] string path)
    {
        return File.ReadAllText(path);
    }
    
    // Template resource - URI: resource://mcp/FileTemplate{?path}
    [McpServerResource, Description("File template")]
    public static string FileTemplate(string path) => $"Content for {path}";
}
```

**Resource Options**:
```csharp
public class McpServerResourceCreateOptions
{
    public string? Name { get; set; }
    public string? Title { get; set; }
    public string? Description { get; set; }
    public string? UriTemplate { get; set; }
    public string? MimeType { get; set; }
    public IList<Icon>? Icons { get; set; }
    public JsonObject? Meta { get; set; }
    public IList<object>? Metadata { get; set; }
}
```

**URI Template Format** (RFC 6570):
- Simple: `resource://mcp/file{?path}`
- Multiple params: `resource://mcp/data{?id,format}`
- Path params: `resource://mcp/users/{userId}/posts`

#### 3. Prompts (McpServerPrompt)

Prompts are templated message generators for LLM interactions.

**Creation Methods**:
```csharp
public static McpServerPrompt Create(Delegate method, McpServerPromptCreateOptions? options = null)
public static McpServerPrompt Create(MethodInfo method, object? target, McpServerPromptCreateOptions? options = null)
```

**Attribute-Based Registration**:
```csharp
[McpServerPromptType]
public static class MyPrompts
{
    [McpServerPrompt, Description("Summarization prompt")]
    public static ChatMessage Summarize(
        [Description("Content to summarize")] string content)
    {
        return new ChatMessage(ChatRole.User, 
            $"Please summarize this content into a single sentence: {content}");
    }
    
    [McpServerPrompt, Description("Code review prompt")]
    public static IList<ChatMessage> CodeReview(
        string code,
        [Description("Programming language")] string language = "C#")
    {
        return new[]
        {
            new ChatMessage(ChatRole.System, "You are an expert code reviewer."),
            new ChatMessage(ChatRole.User, $"Review this {language} code:\n\n{code}")
        };
    }
}
```

---

## Capabilities System

### ServerCapabilities

```csharp
public sealed class ServerCapabilities
{
    // Feature flags
    public IDictionary<string, object>? Experimental { get; set; }
    
    // Core capabilities
    public PromptsCapability? Prompts { get; set; }
    public ResourcesCapability? Resources { get; set; }
    public ToolsCapability? Tools { get; set; }
    public CompletionsCapability? Completions { get; set; }
    public LoggingCapability? Logging { get; set; }
}
```

### Capability Definitions

#### ToolsCapability
```csharp
public sealed class ToolsCapability
{
    public bool ListChanged { get; set; } // Supports tool list change notifications
}
```

#### ResourcesCapability
```csharp
public sealed class ResourcesCapability
{
    public bool Subscribe { get; set; }   // Supports resource subscriptions
    public bool ListChanged { get; set; } // Supports resource list change notifications
}
```

#### PromptsCapability
```csharp
public sealed class PromptsCapability
{
    public bool ListChanged { get; set; } // Supports prompt list change notifications
}
```

### ClientCapabilities

```csharp
public sealed class ClientCapabilities
{
    public IDictionary<string, object>? Experimental { get; set; }
    public RootsCapability? Roots { get; set; }
    public SamplingCapability? Sampling { get; set; }
}
```

---

## Plugin Management

### Registration via Dependency Injection

#### Basic Setup
```csharp
var builder = Host.CreateApplicationBuilder(args);

builder.Services.AddMcpServer()
    .WithStdioServerTransport()
    .WithTools<MyTools>()
    .WithResources<MyResources>()
    .WithPrompts<MyPrompts>();

await builder.Build().RunAsync();
```

#### ASP.NET Core Integration
```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddMcpServer()
    .WithHttpTransport(options =>
    {
        options.IdleTimeout = TimeSpan.FromMinutes(30);
        options.Stateless = false; // Enable SSE endpoint
    })
    .WithTools<EchoTool>()
    .WithTools<WeatherTools>()
    .WithResources<FileResources>();

var app = builder.Build();
app.MapMcp(); // Maps to default route

await app.Run();
```

### Custom Handlers

```csharp
builder.Services.AddMcpServer(options =>
{
    options.ServerInfo = new Implementation
    {
        Name = "MyServer",
        Version = "1.0.0"
    };
    
    options.Handlers = new McpServerHandlers
    {
        ListToolsHandler = async (request, ct) =>
        {
            // Custom tool discovery
            return new ListToolsResult
            {
                Tools = await DiscoverToolsAsync(ct)
            };
        },
        
        CallToolHandler = async (request, ct) =>
        {
            // Custom tool execution
            var result = await ExecuteToolAsync(request.Params, ct);
            return new CallToolResult
            {
                Content = [new TextContentBlock { Text = result }]
            };
        }
    };
});
```

### Filters

Apply cross-cutting concerns to all handlers:

```csharp
builder.Services.AddMcpServer()
    .WithFilter<LoggingFilter>()
    .WithFilter<AuthorizationFilter>()
    .WithFilter<MetricsFilter>();
```

**Filter Implementation**:
```csharp
public class LoggingFilter : IMcpServerFilter
{
    public async ValueTask<TResult> InvokeAsync<TParams, TResult>(
        RequestContext<TParams> context,
        McpRequestHandler<TParams, TResult> next,
        CancellationToken cancellationToken)
    {
        _logger.LogInformation("Handling {Method}", context.Method);
        var result = await next(context, cancellationToken);
        _logger.LogInformation("Completed {Method}", context.Method);
        return result;
    }
}
```

---

## Functions Reference

### Tool Functions

#### Synchronous Tool
```csharp
[McpServerTool, Description("Calculate sum")]
public static int Add(int a, int b) => a + b;
```

#### Asynchronous Tool
```csharp
[McpServerTool, Description("Fetch data from API")]
public static async Task<string> FetchData(string url, HttpClient httpClient, CancellationToken ct)
{
    return await httpClient.GetStringAsync(url, ct);
}
```

#### Tool with DI Parameters
```csharp
[McpServerTool]
public static async Task<string> ProcessOrder(
    string orderId,
    IOrderService orderService,       // Injected from DI
    ILogger<MyTools> logger,          // Injected from DI
    McpServer server,                 // MCP server instance
    CancellationToken cancellationToken)
{
    logger.LogInformation("Processing order {OrderId}", orderId);
    var order = await orderService.GetOrderAsync(orderId, cancellationToken);
    
    // Can use server for sampling
    var summary = await server.AsSamplingChatClient().CompleteAsync(
        $"Summarize this order: {order}",
        cancellationToken: cancellationToken);
    
    return summary.Message.Text;
}
```

#### Tool with Structured Output
```csharp
public record WeatherData(string City, double Temperature, string Condition);

[McpServerTool, Description("Get weather information")]
public static async Task<WeatherData> GetWeather(string city, HttpClient httpClient)
{
    // Returns structured data that gets serialized to JSON schema
    var data = await httpClient.GetFromJsonAsync<WeatherData>($"/weather?city={city}");
    return data;
}
```

### Resource Functions

#### Static Resource
```csharp
[McpServerResource, Description("Get configuration")]
public static string GetConfig()
{
    return JsonSerializer.Serialize(new { Version = "1.0", Environment = "Production" });
}
```

#### Templated Resource
```csharp
[McpServerResource, Description("Read file by path")]
public static async Task<string> ReadFile(
    [Description("File path")] string path,
    IFileSystem fileSystem,
    CancellationToken ct)
{
    if (!File.Exists(path))
        throw new FileNotFoundException($"File not found: {path}");
        
    return await File.ReadAllTextAsync(path, ct);
}
```

#### Resource with Binary Content
```csharp
[McpServerResource, Description("Download file")]
public static async Task<ReadResourceResult> DownloadFile(string url, HttpClient httpClient)
{
    var bytes = await httpClient.GetByteArrayAsync(url);
    
    return new ReadResourceResult
    {
        Contents =
        [
            new BlobResourceContents
            {
                Uri = url,
                MimeType = "application/octet-stream",
                Blob = Convert.ToBase64String(bytes)
            }
        ]
    };
}
```

### Prompt Functions

#### Simple Prompt
```csharp
[McpServerPrompt, Description("Translation prompt")]
public static ChatMessage Translate(
    [Description("Text to translate")] string text,
    [Description("Target language")] string targetLanguage)
{
    return new ChatMessage(ChatRole.User,
        $"Translate the following text to {targetLanguage}:\n\n{text}");
}
```

#### Multi-Message Prompt
```csharp
[McpServerPrompt, Description("Conversation starter")]
public static IList<ChatMessage> StartConversation(
    string topic,
    string tone = "professional")
{
    return new[]
    {
        new ChatMessage(ChatRole.System,
            $"You are a helpful assistant with a {tone} tone."),
        new ChatMessage(ChatRole.User,
            $"Let's discuss: {topic}"),
        new ChatMessage(ChatRole.Assistant,
            "I'd be happy to discuss that topic with you. What specific aspects interest you most?")
    };
}
```

### Completion Functions

```csharp
builder.Services.AddMcpServer()
    .WithCompleteHandler(async (context, ct) =>
    {
        // Provide auto-completion suggestions
        var partialInput = context.Params?.Argument?.Value;
        
        return new CompleteResult
        {
            Completion = new Completion
            {
                Values = await GetSuggestionsAsync(partialInput, ct),
                Total = 10,
                HasMore = true
            }
        };
    });
```

### Custom Request Handlers

```csharp
options.Handlers.NotificationHandlers = new[]
{
    KeyValuePair.Create("custom/event", 
        new Func<JsonRpcNotification, CancellationToken, ValueTask>(
            async (notification, ct) =>
            {
                await HandleCustomEventAsync(notification.Params, ct);
            }))
};
```

---

## Implementation Examples

### Example 1: Simple STDIO Server

```csharp
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using ModelContextProtocol.Server;
using System.ComponentModel;

var builder = Host.CreateApplicationBuilder(args);

// Configure logging to stderr (required for STDIO)
builder.Logging.AddConsole(options =>
{
    options.LogToStandardErrorThreshold = LogLevel.Trace;
});

// Register MCP server
builder.Services.AddMcpServer()
    .WithStdioServerTransport()
    .WithToolsFromAssembly(); // Auto-discover tools in current assembly

await builder.Build().RunAsync();

[McpServerToolType]
public static class EchoTool
{
    [McpServerTool, Description("Echoes the message back to the client.")]
    public static string Echo(string message) => $"Echo: {message}";
}
```

### Example 2: HTTP Server with Multiple Features

```csharp
using Microsoft.AspNetCore.Builder;
using ModelContextProtocol.AspNetCore;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddMcpServer()
    .WithHttpTransport(options =>
    {
        options.IdleTimeout = TimeSpan.FromMinutes(30);
        options.ConfigureSessionOptions = async (httpContext, mcpOptions, ct) =>
        {
            // Per-session configuration
            var user = httpContext.User.Identity?.Name;
            mcpOptions.ServerInstructions = $"Session for user: {user}";
        };
    })
    .WithTools<CalculatorTools>()
    .WithTools<WeatherTools>()
    .WithResources<DataResources>()
    .WithPrompts<CommonPrompts>()
    .WithAuthorizationFilters(); // Enable ASP.NET Core authorization

var app = builder.Build();

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapMcp("/mcp"); // Map to /mcp route

await app.RunAsync();
```

### Example 3: Client Application

```csharp
using ModelContextProtocol.Client;

// Connect to HTTP server
var transport = new HttpClientTransport(new()
{
    Endpoint = new Uri("http://localhost:5000/mcp"),
    TransportMode = HttpTransportMode.StreamableHttp
});

await using var client = await McpClient.CreateAsync(transport);

// List available tools
var tools = await client.ListToolsAsync();
foreach (var tool in tools)
{
    Console.WriteLine($"Tool: {tool.Name} - {tool.Description}");
}

// Call a tool
var result = await client.CallToolAsync("echo", new Dictionary<string, object?>
{
    ["message"] = "Hello, MCP!"
});

Console.WriteLine(result.Content.First(c => c.Type == "text").Text);

// Read a resource
var resourceContent = await client.ReadResourceAsync("resource://mcp/config");
Console.WriteLine(resourceContent.Contents.First().Text);

// Get a prompt
var prompt = await client.GetPromptAsync("translate", new Dictionary<string, string?>
{
    ["text"] = "Hello world",
    ["targetLanguage"] = "Spanish"
});

foreach (var message in prompt.Messages)
{
    Console.WriteLine($"{message.Role}: {message.Content}");
}
```

### Example 4: Advanced Tool with Sampling

```csharp
[McpServerToolType]
public static class AdvancedTools
{
    [McpServerTool, Description("Analyzes code and suggests improvements")]
    public static async Task<string> AnalyzeCode(
        [Description("Code to analyze")] string code,
        [Description("Programming language")] string language,
        McpServer server,
        CancellationToken cancellationToken)
    {
        // Use the server's sampling capability to interact with LLM
        var chatClient = server.AsSamplingChatClient();
        
        var response = await chatClient.CompleteAsync(
            $"Analyze this {language} code and suggest improvements:\n\n{code}",
            new ChatOptions
            {
                MaxOutputTokens = 500,
                Temperature = 0.3f
            },
            cancellationToken: cancellationToken);
        
        return response.Message.Text;
    }
}
```

### Example 5: Resource Subscriptions

```csharp
builder.Services.AddMcpServer(options =>
{
    options.Capabilities = new ServerCapabilities
    {
        Resources = new ResourcesCapability
        {
            Subscribe = true,
            ListChanged = true
        }
    };
})
.WithResources<LiveDataResources>()
.WithSubscribeToResourcesHandler(async (context, ct) =>
{
    var uri = context.Params?.Uri;
    await SubscriptionManager.AddSubscriptionAsync(uri, context.Server, ct);
    return new EmptyResult();
})
.WithUnsubscribeFromResourcesHandler(async (context, ct) =>
{
    var uri = context.Params?.Uri;
    await SubscriptionManager.RemoveSubscriptionAsync(uri, ct);
    return new EmptyResult();
});

// Later, notify clients of resource changes
await server.SendNotificationAsync("notifications/resources/updated", new
{
    uri = "resource://mcp/livedata"
});
```

### Example 6: Authorization with ASP.NET Core

```csharp
[McpServerToolType]
[Authorize(Roles = "Admin")] // Class-level authorization
public static class AdminTools
{
    [McpServerTool]
    [Authorize(Policy = "RequireElevatedAccess")]
    public static async Task<string> DeleteUser(
        string userId,
        IUserService userService,
        ClaimsPrincipal user) // Injected from ASP.NET Core
    {
        var actorId = user.FindFirstValue(ClaimTypes.NameIdentifier);
        await userService.DeleteUserAsync(userId, actorId);
        return $"User {userId} deleted by {actorId}";
    }
}
```

---

## Best Practices

### 1. Error Handling

```csharp
[McpServerTool]
public static async Task<string> SafeTool(string input)
{
    try
    {
        // Tool logic
        return "Success";
    }
    catch (ArgumentException ex)
    {
        throw new McpProtocolException(
            $"Invalid argument: {ex.Message}",
            McpErrorCode.InvalidParams);
    }
    catch (Exception ex)
    {
        throw new McpProtocolException(
            "Internal error occurred",
            McpErrorCode.InternalError);
    }
}
```

### 2. Logging

```csharp
[McpServerTool]
public static async Task<string> LoggedTool(
    string input,
    ILogger<MyTools> logger,
    CancellationToken ct)
{
    logger.LogInformation("Processing input: {Input}", input);
    
    try
    {
        var result = await ProcessAsync(input, ct);
        logger.LogInformation("Successfully processed");
        return result;
    }
    catch (Exception ex)
    {
        logger.LogError(ex, "Error processing input");
        throw;
    }
}
```

### 3. Cancellation Support

```csharp
[McpServerTool]
public static async Task<string> LongRunningTool(
    string input,
    CancellationToken cancellationToken)
{
    for (int i = 0; i < 100; i++)
    {
        cancellationToken.ThrowIfCancellationRequested();
        await Task.Delay(100, cancellationToken);
        // Process chunk
    }
    
    return "Completed";
}
```

### 4. Dependency Injection

```csharp
// Register services
builder.Services.AddHttpClient<IWeatherService, WeatherService>();
builder.Services.AddScoped<IDataProcessor, DataProcessor>();
builder.Services.AddSingleton<ICache, MemoryCache>();

// Use in tools
[McpServerTool]
public static async Task<string> ProcessData(
    string data,
    IDataProcessor processor,     // Scoped service
    ICache cache,                 // Singleton service
    IWeatherService weather,      // HttpClient-backed service
    CancellationToken ct)
{
    var cached = await cache.GetOrCreateAsync(data, async () =>
    {
        return await processor.ProcessAsync(data, ct);
    });
    
    return cached;
}
```

### 5. Structured Responses

```csharp
public record AnalysisResult(
    string Summary,
    int Score,
    List<string> Suggestions,
    Dictionary<string, object> Metadata);

[McpServerTool, Description("Analyze content")]
public static async Task<AnalysisResult> AnalyzeContent(string content)
{
    // Returns strongly-typed result
    return new AnalysisResult(
        Summary: "Analysis complete",
        Score: 95,
        Suggestions: ["Improve structure", "Add examples"],
        Metadata: new() { ["version"] = "1.0" }
    );
}
```

### 6. Progress Reporting

```csharp
[McpServerTool]
public static async Task<string> ProcessWithProgress(
    string input,
    McpServer server,
    CancellationToken ct)
{
    // Send progress notifications
    await server.SendNotificationAsync("notifications/progress", new
    {
        progressToken = "task-123",
        progress = 0.0,
        total = 100.0
    });
    
    for (int i = 0; i < 100; i++)
    {
        await Task.Delay(100, ct);
        
        await server.SendNotificationAsync("notifications/progress", new
        {
            progressToken = "task-123",
            progress = (double)(i + 1),
            total = 100.0
        });
    }
    
    return "Complete";
}
```

### 7. Resource Templates Best Practices

```csharp
// Good: Clear parameter names, proper validation
[McpServerResource, Description("Get user profile")]
public static async Task<string> GetUserProfile(
    [Description("User identifier")] string userId,
    IUserService userService)
{
    if (string.IsNullOrWhiteSpace(userId))
        throw new ArgumentException("User ID is required");
        
    var user = await userService.GetUserAsync(userId);
    return JsonSerializer.Serialize(user);
}

// URI generated: resource://mcp/GetUserProfile{?userId}
```

### 8. Testing

```csharp
[Fact]
public async Task TestToolExecution()
{
    // Arrange
    var services = new ServiceCollection();
    services.AddMcpServer()
        .WithTools<MyTools>();
    
    var provider = services.BuildServiceProvider();
    var options = provider.GetRequiredService<IOptions<McpServerOptions>>().Value;
    
    // Get tool
    var tool = options.ToolCollection.First(t => t.ProtocolTool.Name == "echo");
    
    // Act
    var result = await tool.InvokeAsync(
        new Dictionary<string, object?> { ["message"] = "test" },
        provider);
    
    // Assert
    Assert.Equal("Echo: test", result.Content.First().Text);
}
```

---

## Appendix: Protocol Specifications

### Error Codes
```csharp
public static class McpErrorCode
{
    public const int ParseError = -32700;
    public const int InvalidRequest = -32600;
    public const int MethodNotFound = -32601;
    public const int InvalidParams = -32602;
    public const int InternalError = -32603;
}
```

### Content Types
- `text/plain` - Plain text
- `text/uri-list` - List of URIs
- `application/json` - JSON data
- `application/octet-stream` - Binary data
- `image/png`, `image/jpeg` - Images
- Custom MIME types supported

### URI Schemes
- `resource://mcp/` - MCP resources
- `file://` - File system resources
- `http://`, `https://` - Web resources
- Custom schemes supported via URI templates

---

## Summary

This plugin framework based on the MCP C# SDK provides:

1. **Flexible Architecture**: Support for multiple transport mechanisms and hosting models
2. **Type Safety**: Strong typing with JSON schema validation
3. **Extensibility**: Easy addition of tools, resources, and prompts
4. **Integration**: Native .NET DI and ASP.NET Core support
5. **Real-time Communication**: Streaming, notifications, and subscriptions
6. **Production Ready**: Comprehensive error handling, logging, and testing support

The framework is suitable for building:
- Plugin systems for desktop applications
- Microservice architectures
- LLM-powered tools and agents
- Real-time data integration systems
- API gateways with dynamic capabilities

For the latest documentation and examples, refer to:
- GitHub: https://github.com/modelcontextprotocol/csharp-sdk
- NuGet: https://www.nuget.org/packages/ModelContextProtocol
- Specification: https://spec.modelcontextprotocol.io/

---

**Document Version**: 1.0  
**Last Updated**: November 11, 2025  
**Based On**: MCP C# SDK (MIT License)
