# Task 14: MCP Server Protocol Implementation - Complete Architecture and Integration Guide

## Overview: Model Context Protocol Bridge

The myMCP Server implements the Model Context Protocol (MCP) to enable seamless integration with Claude Desktop and other MCP-compatible systems. It serves as a critical bridge between external AI systems and the internal myMCP fantasy learning ecosystem, translating protocol messages while preserving the immersive educational experience.

## MCP Architecture Overview

```mermaid
graph TB
    subgraph "External MCP Ecosystem"
        A[Claude Desktop] --> B[MCP Client]
        C[Other AI Systems] --> B
        D[Third-party Tools] --> B
    end
    
    subgraph "myMCP Server (stdio)"
        B --> E[MCP Protocol Handler]
        E --> F[Message Parser]
        F --> G[API Translation Layer]
        G --> H[Resource Manager]
        H --> I[Tool Executor]
    end
    
    subgraph "Internal myMCP Ecosystem"
        I --> J[HTTP API Client]
        J --> K[myMCP Engine]
        K --> L[Game State]
        K --> M[Quest System]
        K --> N[Player Management]
        K --> O[NPC Interactions]
    end
    
    subgraph "Protocol Flow"
        P[stdio Input] --> Q[MCP Message]
        Q --> R[API Request]
        R --> S[Engine Response]
        S --> T[MCP Response]
        T --> U[stdio Output]
    end
    
    style E fill:#e3f2fd
    style G fill:#f3e5f5
    style K fill:#e8f5e8
```

---

## MCP Protocol Specification Implementation

### Core Protocol Message Types

```
                    📡 MCP MESSAGE ARCHITECTURE 📡
                           
    ┌─────────────────────────────────────────────────────────────────┐
    │                    MCP PROTOCOL MESSAGES                        │
    ├─────────────────────────────────────────────────────────────────┤
    │                                                                 │
    │  🔧 INITIALIZATION MESSAGES                                     │
    │  ┌─────────────────┬─────────────────┬─────────────────────────┐ │
    │  │ initialize      │ initialized     │ capabilities            │ │
    │  │ ─────────────── │ ─────────────── │ ─────────────────────── │ │
    │  │ Client → Server │ Server → Client │ Bidirectional Exchange  │ │
    │  │                 │                 │                         │ │
    │  │ • Protocol ver  │ • Server info   │ • Supported operations  │ │
    │  │ • Client caps   │ • Session ID    │ • Resource types        │ │
    │  │ • Auth tokens   │ • Welcome msg   │ • Tool availability     │ │
    │  └─────────────────┴─────────────────┴─────────────────────────┘ │
    │                                                                 │
    │  📋 RESOURCE MESSAGES                                           │
    │  ┌─────────────────┬─────────────────┬─────────────────────────┐ │
    │  │ resources/list  │ resources/read  │ resources/subscribe     │ │
    │  │ ─────────────── │ ─────────────── │ ─────────────────────── │ │
    │  │ List available  │ Read resource   │ Watch for changes       │ │
    │  │ game resources  │ content         │                         │ │
    │  │                 │                 │                         │ │
    │  │ • Quest data    │ • Player state  │ • Real-time updates     │ │
    │  │ • Player info   │ • Quest progress│ • Event notifications   │ │
    │  │ • System status │ • Logs/metrics  │ • State changes         │ │
    │  └─────────────────┴─────────────────┴─────────────────────────┘ │
    │                                                                 │
    │  🛠️ TOOL MESSAGES                                               │
    │  ┌─────────────────┬─────────────────┬─────────────────────────┐ │
    │  │ tools/list      │ tools/call      │ tools/result            │ │
    │  │ ─────────────── │ ─────────────── │ ─────────────────────── │ │
    │  │ Available tools │ Execute tool    │ Tool execution result   │ │
    │  │                 │                 │                         │ │
    │  │ • Chat with bot │ • Start quest   │ • Success/failure       │ │
    │  │ • Quest actions │ • Update score  │ • Response data         │ │
    │  │ • Admin ops     │ • Player mgmt   │ • Error details         │ │
    │  └─────────────────┴─────────────────┴─────────────────────────┘ │
    │                                                                 │
    │  📢 NOTIFICATION MESSAGES                                       │
    │  ┌─────────────────┬─────────────────┬─────────────────────────┐ │
    │  │ notification    │ progress        │ cancelled               │ │
    │  │ ─────────────── │ ─────────────── │ ─────────────────────── │ │
    │  │ System events   │ Long operations │ Operation cancellation  │ │
    │  │                 │                 │                         │ │
    │  │ • Quest events  │ • Quest progress│ • User cancellation     │ │
    │  │ • System alerts │ • Sync status   │ • Timeout handling      │ │
    │  │ • State changes │ • File uploads  │ • Error recovery        │ │
    │  └─────────────────┴─────────────────┴─────────────────────────┘ │
    └─────────────────────────────────────────────────────────────────┘
```

### MCP Message Structure Definition

```typescript
// Core MCP Message Types
interface MCPMessage {
  jsonrpc: "2.0";
  id?: string | number;
  method?: string;
  params?: Record<string, any>;
  result?: any;
  error?: MCPError;
}

interface MCPError {
  code: number;
  message: string;
  data?: any;
}

// Initialization Messages
interface InitializeRequest extends MCPMessage {
  method: "initialize";
  params: {
    protocolVersion: string;
    capabilities: ClientCapabilities;
    clientInfo: {
      name: string;
      version: string;
    };
  };
}

interface InitializeResponse extends MCPMessage {
  result: {
    protocolVersion: string;
    capabilities: ServerCapabilities;
    serverInfo: {
      name: string;
      version: string;
    };
  };
}

interface ClientCapabilities {
  resources?: {
    subscribe?: boolean;
    listChanged?: boolean;
  };
  tools?: {
    listChanged?: boolean;
  };
  logging?: {};
}

interface ServerCapabilities {
  logging?: {};
  resources?: {
    subscribe?: boolean;
    listChanged?: boolean;
  };
  tools?: {
    listChanged?: boolean;
  };
}

// Resource Messages
interface ResourceListRequest extends MCPMessage {
  method: "resources/list";
  params?: {
    cursor?: string;
  };
}

interface ResourceListResponse extends MCPMessage {
  result: {
    resources: Resource[];
    nextCursor?: string;
  };
}

interface Resource {
  uri: string;
  name: string;
  description?: string;
  mimeType?: string;
  annotations?: {
    audience?: string[];
    priority?: number;
  };
}

// Tool Messages
interface ToolListRequest extends MCPMessage {
  method: "tools/list";
  params?: {
    cursor?: string;
  };
}

interface ToolListResponse extends MCPMessage {
  result: {
    tools: Tool[];
    nextCursor?: string;
  };
}

interface Tool {
  name: string;
  description: string;
  inputSchema: {
    type: "object";
    properties: Record<string, any>;
    required?: string[];
  };
}

interface ToolCallRequest extends MCPMessage {
  method: "tools/call";
  params: {
    name: string;
    arguments: Record<string, any>;
  };
}

interface ToolCallResponse extends MCPMessage {
  result: {
    content: ToolContent[];
    isError?: boolean;
  };
}

interface ToolContent {
  type: "text" | "image" | "resource";
  text?: string;
  data?: string;
  mimeType?: string;
}
```

---

## stdio Communication Implementation

### stdio Message Flow Architecture

```mermaid
sequenceDiagram
    participant Claude as Claude Desktop
    participant MCP as MCP Server
    participant Engine as myMCP Engine
    
    Note over Claude,Engine: Session Initialization
    
    Claude->>MCP: stdio: initialize request
    MCP->>MCP: Parse JSON-RPC message
    MCP->>Engine: GET /health (validate connection)
    Engine-->>MCP: Health status
    MCP-->>Claude: stdio: initialize response
    
    Claude->>MCP: stdio: initialized notification
    MCP->>MCP: Session established
    
    Note over Claude,Engine: Resource Discovery
    
    Claude->>MCP: stdio: resources/list
    MCP->>Engine: GET /api/state/{playerId}
    MCP->>Engine: GET /api/quests/{playerId}
    Engine-->>MCP: Game state & quest data
    MCP->>MCP: Transform to MCP resources
    MCP-->>Claude: stdio: resource list
    
    Note over Claude,Engine: Tool Execution
    
    Claude->>MCP: stdio: tools/call "chat_with_bot"
    MCP->>MCP: Parse tool call parameters
    MCP->>Engine: POST /api/actions/{playerId}
    Engine->>Engine: Process chat action
    Engine-->>MCP: Bot response
    MCP->>MCP: Transform to MCP format
    MCP-->>Claude: stdio: tool result
    
    Note over Claude,Engine: Real-time Updates
    
    Engine->>MCP: WebSocket: state update
    MCP->>MCP: Transform to MCP notification
    MCP-->>Claude: stdio: notification
```

### stdio Handler Implementation

```typescript
class StdioHandler {
  private inputBuffer: string = '';
  private messageQueue: MCPMessage[] = [];
  private isProcessing: boolean = false;
  
  constructor(
    private protocolHandler: MCPProtocolHandler,
    private logger: Logger
  ) {
    this.setupStdioListeners();
  }
  
  private setupStdioListeners(): void {
    // Handle incoming stdio messages
    process.stdin.setEncoding('utf8');
    process.stdin.on('data', (chunk: string) => {
      this.handleIncomingData(chunk);
    });
    
    process.stdin.on('end', () => {
      this.handleStdioEnd();
    });
    
    process.stdin.on('error', (error) => {
      this.handleStdioError(error);
    });
    
    // Handle outgoing stdio messages
    process.stdout.on('error', (error) => {
      this.logger.error('stdout error:', error);
    });
  }
  
  private handleIncomingData(chunk: string): void {
    this.inputBuffer += chunk;
    this.processMessages();
  }
  
  private processMessages(): void {
    if (this.isProcessing) return;
    this.isProcessing = true;
    
    try {
      // Split buffer into individual JSON messages
      const messages = this.extractMessages(this.inputBuffer);
      
      for (const messageText of messages) {
        try {
          const message: MCPMessage = JSON.parse(messageText);
          this.validateMessage(message);
          this.messageQueue.push(message);
        } catch (parseError) {
          this.logger.error('Failed to parse MCP message:', parseError);
          this.sendError(-32700, 'Parse error', parseError.message);
        }
      }
      
      // Process queued messages
      this.processMessageQueue();
      
    } finally {
      this.isProcessing = false;
    }
  }
  
  private extractMessages(buffer: string): string[] {
    const messages: string[] = [];
    const lines = buffer.split('\n');
    
    // Keep incomplete message in buffer
    this.inputBuffer = lines.pop() || '';
    
    // Process complete messages
    for (const line of lines) {
      const trimmed = line.trim();
      if (trimmed) {
        messages.push(trimmed);
      }
    }
    
    return messages;
  }
  
  private validateMessage(message: MCPMessage): void {
    // Validate JSON-RPC 2.0 format
    if (message.jsonrpc !== '2.0') {
      throw new Error('Invalid JSON-RPC version');
    }
    
    // Validate message structure
    const isRequest = message.method !== undefined;
    const isResponse = message.result !== undefined || message.error !== undefined;
    
    if (!isRequest && !isResponse) {
      throw new Error('Invalid message: missing method or result/error');
    }
    
    if (isRequest && message.id === undefined) {
      // Notification - no response expected
      this.logger.debug('Received notification:', message.method);
    }
  }
  
  private async processMessageQueue(): Promise<void> {
    while (this.messageQueue.length > 0) {
      const message = this.messageQueue.shift()!;
      
      try {
        const response = await this.protocolHandler.handleMessage(message);
        if (response) {
          this.sendMessage(response);
        }
      } catch (error) {
        this.logger.error('Error processing message:', error);
        
        if (message.id !== undefined) {
          this.sendError(-32603, 'Internal error', error.message, message.id);
        }
      }
    }
  }
  
  public sendMessage(message: MCPMessage): void {
    try {
      const messageText = JSON.stringify(message);
      process.stdout.write(messageText + '\n');
      this.logger.debug('Sent MCP message:', message.method || 'response');
    } catch (error) {
      this.logger.error('Failed to send message:', error);
    }
  }
  
  public sendError(code: number, message: string, data?: any, id?: string | number): void {
    const errorResponse: MCPMessage = {
      jsonrpc: '2.0',
      id: id || null,
      error: {
        code,
        message,
        data
      }
    };
    
    this.sendMessage(errorResponse);
  }
  
  private handleStdioEnd(): void {
    this.logger.info('stdio input ended');
    process.exit(0);
  }
  
  private handleStdioError(error: Error): void {
    this.logger.error('stdio error:', error);
    process.exit(1);
  }
}
```

---

## API Translation Layer

### Protocol Translation Architecture

```mermaid
graph TB
    subgraph "MCP Protocol Layer"
        A[MCP Message] --> B[Message Parser]
        B --> C[Protocol Validator]
        C --> D[Parameter Extractor]
    end
    
    subgraph "Translation Layer"
        D --> E[API Mapper]
        E --> F[Parameter Transformer]
        F --> G[Request Builder]
        G --> H[Response Transformer]
    end
    
    subgraph "myMCP Engine API"
        H --> I[HTTP Client]
        I --> J[Engine Endpoint]
        J --> K[Game Logic]
        K --> L[Response Data]
    end
    
    subgraph "Response Flow"
        L --> M[API Response]
        M --> N[Data Transformer]
        N --> O[MCP Formatter]
        O --> P[stdio Output]
    end
    
    style E fill:#e3f2fd
    style F fill:#f3e5f5
    style N fill:#e8f5e8
```

### Translation Implementation

```typescript
class APITranslationLayer {
  private engineClient: EngineAPIClient;
  private resourceManager: ResourceManager;
  private toolRegistry: ToolRegistry;
  
  constructor(
    private engineBaseUrl: string,
    private defaultPlayerId: string
  ) {
    this.engineClient = new EngineAPIClient(engineBaseUrl);
    this.resourceManager = new ResourceManager(this.engineClient);
    this.toolRegistry = new ToolRegistry(this.engineClient);
  }
  
  // Resource Operations Translation
  async translateResourceList(params?: any): Promise<ResourceListResponse> {
    try {
      // Fetch game state and quest data from engine
      const [gameState, questData, systemHealth] = await Promise.all([
        this.engineClient.getGameState(this.defaultPlayerId),
        this.engineClient.getQuests(this.defaultPlayerId),
        this.engineClient.getHealth()
      ]);
      
      // Transform to MCP resources
      const resources: Resource[] = [
        {
          uri: `myMCP://player/${this.defaultPlayerId}/state`,
          name: "Player Game State",
          description: "Current player status, score, level, and session information",
          mimeType: "application/json",
          annotations: {
            audience: ["player", "admin"],
            priority: 1
          }
        },
        {
          uri: `myMCP://player/${this.defaultPlayerId}/quests/available`,
          name: "Available Quests",
          description: "List of quests the player can start",
          mimeType: "application/json",
          annotations: {
            audience: ["player"],
            priority: 2
          }
        },
        {
          uri: `myMCP://player/${this.defaultPlayerId}/quests/active`,
          name: "Active Quest",
          description: "Currently active quest with progress details",
          mimeType: "application/json",
          annotations: {
            audience: ["player", "gamemaster"],
            priority: 1
          }
        },
        {
          uri: `myMCP://player/${this.defaultPlayerId}/conversation_history`,
          name: "Conversation History",
          description: "Recent chat messages and bot interactions",
          mimeType: "application/json",
          annotations: {
            audience: ["player"],
            priority: 3
          }
        },
        {
          uri: "myMCP://system/health",
          name: "System Health",
          description: "Current system status and performance metrics",
          mimeType: "application/json",
          annotations: {
            audience: ["admin"],
            priority: 2
          }
        }
      ];
      
      return {
        jsonrpc: "2.0",
        result: {
          resources: resources,
          nextCursor: undefined // No pagination for now
        }
      };
      
    } catch (error) {
      throw new MCPTranslationError(
        'Failed to fetch resources from engine',
        error
      );
    }
  }
  
  async translateResourceRead(uri: string): Promise<any> {
    const parsedUri = this.parseResourceUri(uri);
    
    switch (parsedUri.type) {
      case 'player_state':
        return await this.getPlayerStateResource(parsedUri.playerId);
        
      case 'quests_available':
        return await this.getAvailableQuestsResource(parsedUri.playerId);
        
      case 'quests_active':
        return await this.getActiveQuestResource(parsedUri.playerId);
        
      case 'conversation_history':
        return await this.getConversationHistoryResource(parsedUri.playerId);
        
      case 'system_health':
        return await this.getSystemHealthResource();
        
      default:
        throw new MCPTranslationError(`Unknown resource type: ${parsedUri.type}`);
    }
  }
  
  // Tool Operations Translation
  async translateToolsList(): Promise<ToolListResponse> {
    const tools: Tool[] = [
      {
        name: "chat_with_bot",
        description: "Send a message to the fantasy bot and receive a response",
        inputSchema: {
          type: "object",
          properties: {
            message: {
              type: "string",
              description: "The message to send to the bot"
            },
            player_id: {
              type: "string",
              description: "Player ID (optional, uses default if not provided)"
            }
          },
          required: ["message"]
        }
      },
      {
        name: "start_quest",
        description: "Start a new quest adventure",
        inputSchema: {
          type: "object",
          properties: {
            quest_id: {
              type: "string",
              description: "ID of the quest to start"
            },
            player_id: {
              type: "string",
              description: "Player ID (optional, uses default if not provided)"
            }
          },
          required: ["quest_id"]
        }
      },
      {
        name: "complete_quest_step",
        description: "Mark a quest step as completed",
        inputSchema: {
          type: "object",
          properties: {
            step_id: {
              type: "string",
              description: "ID of the quest step to complete"
            },
            player_id: {
              type: "string",
              description: "Player ID (optional, uses default if not provided)"
            }
          },
          required: ["step_id"]
        }
      },
      {
        name: "get_player_status",
        description: "Get current player status and statistics",
        inputSchema: {
          type: "object",
          properties: {
            player_id: {
              type: "string",
              description: "Player ID (optional, uses default if not provided)"
            }
          },
          required: []
        }
      },
      {
        name: "update_player_score",
        description: "Update player score (admin operation)",
        inputSchema: {
          type: "object",
          properties: {
            score: {
              type: "number",
              description: "New score value"
            },
            player_id: {
              type: "string",
              description: "Player ID (optional, uses default if not provided)"
            }
          },
          required: ["score"]
        }
      },
      {
        name: "get_quest_progress",
        description: "Get detailed quest progress information",
        inputSchema: {
          type: "object",
          properties: {
            quest_id: {
              type: "string",
              description: "ID of the quest to check (optional, checks active quest if not provided)"
            },
            player_id: {
              type: "string",
              description: "Player ID (optional, uses default if not provided)"
            }
          },
          required: []
        }
      }
    ];
    
    return {
      jsonrpc: "2.0",
      result: {
        tools: tools,
        nextCursor: undefined
      }
    };
  }
  
  async translateToolCall(name: string, args: Record<string, any>): Promise<ToolCallResponse> {
    const playerId = args.player_id || this.defaultPlayerId;
    
    try {
      switch (name) {
        case "chat_with_bot":
          return await this.executeChatTool(playerId, args.message);
          
        case "start_quest":
          return await this.executeStartQuestTool(playerId, args.quest_id);
          
        case "complete_quest_step":
          return await this.executeCompleteStepTool(playerId, args.step_id);
          
        case "get_player_status":
          return await this.executeGetStatusTool(playerId);
          
        case "update_player_score":
          return await this.executeUpdateScoreTool(playerId, args.score);
          
        case "get_quest_progress":
          return await this.executeGetQuestProgressTool(playerId, args.quest_id);
          
        default:
          throw new MCPTranslationError(`Unknown tool: ${name}`);
      }
      
    } catch (error) {
      return {
        jsonrpc: "2.0",
        result: {
          content: [{
            type: "text",
            text: `Error executing tool ${name}: ${error.message}`
          }],
          isError: true
        }
      };
    }
  }
  
  // Tool Execution Methods
  private async executeChatTool(playerId: string, message: string): Promise<ToolCallResponse> {
    const response = await this.engineClient.executeAction(playerId, {
      type: 'CHAT',
      payload: { message },
      playerId
    });
    
    const botResponse = response.botResponse?.message || 'No response from bot';
    
    return {
      jsonrpc: "2.0",
      result: {
        content: [{
          type: "text",
          text: `🤖 Bot Response: ${botResponse}`
        }],
        isError: false
      }
    };
  }
  
  private async executeStartQuestTool(playerId: string, questId: string): Promise<ToolCallResponse> {
    const response = await this.engineClient.executeAction(playerId, {
      type: 'START_QUEST',
      payload: { questId },
      playerId
    });
    
    return {
      jsonrpc: "2.0",
      result: {
        content: [{
          type: "text",
          text: `⚔️ Quest Started: ${response.quest || questId}\n🎯 Status: ${response.status || 'started'}`
        }],
        isError: false
      }
    };
  }
  
  private async executeGetStatusTool(playerId: string): Promise<ToolCallResponse> {
    const gameState = await this.engineClient.getGameState(playerId);
    
    const statusText = `
👤 Player: ${gameState.player.name}
⭐ Score: ${gameState.player.score} points
🎯 Level: ${gameState.player.level}
📍 Location: ${gameState.player.location}
💭 Status: ${gameState.player.status}
⚔️ Current Quest: ${gameState.player.currentQuest || 'None'}
🎲 Turn Count: ${gameState.session.turnCount}
💬 Messages: ${gameState.session.conversationHistory.length}
    `.trim();
    
    return {
      jsonrpc: "2.0",
      result: {
        content: [{
          type: "text",
          text: statusText
        }],
        isError: false
      }
    };
  }
  
  // Resource Reading Methods
  private async getPlayerStateResource(playerId: string): Promise<any> {
    const gameState = await this.engineClient.getGameState(playerId);
    return {
      type: "player_state",
      data: gameState,
      metadata: {
        lastUpdated: gameState.metadata.lastUpdated,
        version: gameState.metadata.version
      }
    };
  }
  
  private async getConversationHistoryResource(playerId: string): Promise<any> {
    const gameState = await this.engineClient.getGameState(playerId);
    return {
      type: "conversation_history",
      data: gameState.session.conversationHistory,
      metadata: {
        messageCount: gameState.session.conversationHistory.length,
        lastMessage: gameState.session.conversationHistory[gameState.session.conversationHistory.length - 1]?.timestamp
      }
    };
  }
  
  // Utility Methods
  private parseResourceUri(uri: string): ParsedResourceUri {
    // Parse myMCP:// URIs
    const match = uri.match(/^myMCP:\/\/([^\/]+)\/(.+)$/);
    if (!match) {
      throw new MCPTranslationError(`Invalid resource URI: ${uri}`);
    }
    
    const [, category, path] = match;
    
    if (category === 'player') {
      const pathMatch = path.match(/^([^\/]+)\/(.+)$/);
      if (!pathMatch) {
        throw new MCPTranslationError(`Invalid player resource path: ${path}`);
      }
      
      const [, playerId, resourceType] = pathMatch;
      
      return {
        category,
        playerId,
        type: resourceType.replace(/\//g, '_')
      };
    }
    
    return {
      category,
      type: path.replace(/\//g, '_')
    };
  }
}

interface ParsedResourceUri {
  category: string;
  playerId?: string;
  type: string;
}

class MCPTranslationError extends Error {
  constructor(message: string, public originalError?: Error) {
    super(message);
    this.name = 'MCPTranslationError';
  }
}
```

---

## Resource Management System

### Fantasy Resource Mapping

```
                       🗂️ myMCP RESOURCE REGISTRY 🗂️
                              
    ┌──────────────────────────────────────────────────────────────────────┐
    │                        RESOURCE CATEGORIES                           │
    ├──────────────────────────────────────────────────────────────────────┤
    │                                                                      │
    │  🏰 PLAYER RESOURCES                                                 │
    │  ┌────────────────────┬────────────────────┬────────────────────────┐ │
    │  │ myMCP://player/    │ myMCP://player/    │ myMCP://player/        │ │
    │  │ {id}/state         │ {id}/quests        │ {id}/conversations     │ │
    │  │ ──────────────────│ ──────────────────│ ────────────────────── │ │
    │  │ • Current status   │ • Available quests │ • Chat history         │ │
    │  │ • Score & level    │ • Active quest     │ • Bot interactions     │ │
    │  │ • Location info    │ • Completed quests │ • Message metadata     │ │
    │  │ • Session data     │ • Progress details │ • Sentiment analysis   │ │
    │  └────────────────────┴────────────────────┴────────────────────────┘ │
    │                                                                      │
    │  🎯 QUEST RESOURCES                                                  │
    │  ┌────────────────────┬────────────────────┬────────────────────────┐ │
    │  │ myMCP://quest/     │ myMCP://quest/     │ myMCP://quest/         │ │
    │  │ {id}/definition    │ {id}/progress      │ {id}/analytics         │ │
    │  │ ──────────────────│ ──────────────────│ ────────────────────── │ │
    │  │ • Quest metadata   │ • Step completion  │ • Success rates        │ │
    │  │ • Learning goals   │ • Time tracking    │ • Difficulty analysis  │ │
    │  │ • Reward structure │ • Hint usage       │ • Player performance   │ │
    │  │ • Prerequisites    │ • Error patterns   │ • Improvement areas    │ │
    │  └────────────────────┴────────────────────┴────────────────────────┘ │
    │                                                                      │
    │  🤖 NPC RESOURCES                                                    │
    │  ┌────────────────────┬────────────────────┬────────────────────────┐ │
    │  │ myMCP://npc/       │ myMCP://npc/       │ myMCP://npc/           │ │
    │  │ {id}/behavior      │ {id}/conversations │ {id}/performance       │ │
    │  │ ──────────────────│ ──────────────────│ ────────────────────── │ │
    │  │ • Personality      │ • Active chats     │ • Response quality     │ │
    │  │ • Response style   │ • Message history  │ • User satisfaction    │ │
    │  │ • Knowledge domain │ • Context tracking │ • Learning adaptation  │ │
    │  │ • Interaction rules│ • Sentiment flow   │ • Usage statistics     │ │
    │  └────────────────────┴────────────────────┴────────────────────────┘ │
    │                                                                      │
    │  ⚙️ SYSTEM RESOURCES                                                 │
    │  ┌────────────────────┬────────────────────┬────────────────────────┐ │
    │  │ myMCP://system/    │ myMCP://system/    │ myMCP://system/        │ │
    │  │ health             │ metrics            │ logs                   │ │
    │  │ ──────────────────│ ──────────────────│ ────────────────────── │ │
    │  │ • Service status   │ • Performance data │ • Error logs           │ │
    │  │ • API health       │ • Usage statistics │ • Audit trails        │ │
    │  │ • Database state   │ • Capacity metrics │ • Debug information    │ │
    │  │ • Integration status│ • Trend analysis   │ • Security events     │ │
    │  └────────────────────┴────────────────────┴────────────────────────┘ │
    └──────────────────────────────────────────────────────────────────────┘
```

### Resource Manager Implementation

```typescript
class ResourceManager {
  private resourceCache: Map<string, CachedResource> = new Map();
  private subscriptions: Map<string, ResourceSubscription[]> = new Map();
  private cacheTimeout: number = 30000; // 30 seconds
  
  constructor(
    private engineClient: EngineAPIClient,
    private websocketManager: WebSocketManager
  ) {
    this.setupWebSocketListeners();
  }
  
  async getResource(uri: string): Promise<ResourceContent> {
    // Check cache first
    const cached = this.resourceCache.get(uri);
    if (cached && !this.isCacheExpired(cached)) {
      return cached.content;
    }
    
    // Fetch fresh resource
    const content = await this.fetchResourceFromEngine(uri);
    
    // Update cache
    this.resourceCache.set(uri, {
      content,
      timestamp: Date.now(),
      etag: this.generateETag(content)
    });
    
    return content;
  }
  
  async subscribeToResource(uri: string, callback: (content: ResourceContent) => void): Promise<string> {
    const subscriptionId = generateSubscriptionId();
    
    if (!this.subscriptions.has(uri)) {
      this.subscriptions.set(uri, []);
    }
    
    this.subscriptions.get(uri)!.push({
      id: subscriptionId,
      callback,
      uri
    });
    
    // Send initial resource content
    try {
      const content = await this.getResource(uri);
      callback(content);
    } catch (error) {
      console.error(`Failed to send initial content for ${uri}:`, error);
    }
    
    return subscriptionId;
  }
  
  unsubscribeFromResource(subscriptionId: string): boolean {
    for (const [uri, subscriptions] of this.subscriptions.entries()) {
      const index = subscriptions.findIndex(sub => sub.id === subscriptionId);
      if (index >= 0) {
        subscriptions.splice(index, 1);
        if (subscriptions.length === 0) {
          this.subscriptions.delete(uri);
        }
        return true;
      }
    }
    return false;
  }
  
  private async fetchResourceFromEngine(uri: string): Promise<ResourceContent> {
    const parsedUri = this.parseResourceUri(uri);
    
    switch (parsedUri.category) {
      case 'player':
        return await this.fetchPlayerResource(parsedUri);
        
      case 'quest':
        return await this.fetchQuestResource(parsedUri);
        
      case 'npc':
        return await this.fetchNPCResource(parsedUri);
        
      case 'system':
        return await this.fetchSystemResource(parsedUri);
        
      default:
        throw new Error(`Unknown resource category: ${parsedUri.category}`);
    }
  }
  
  private async fetchPlayerResource(parsedUri: ParsedResourceUri): Promise<ResourceContent> {
    const playerId = parsedUri.playerId!;
    
    switch (parsedUri.resourceType) {
      case 'state':
        const gameState = await this.engineClient.getGameState(playerId);
        return {
          uri: parsedUri.originalUri,
          mimeType: 'application/json',
          data: gameState,
          metadata: {
            lastUpdated: gameState.metadata.lastUpdated,
            version: gameState.metadata.version,
            size: JSON.stringify(gameState).length
          }
        };
        
      case 'quests':
        const questData = await this.engineClient.getQuests(playerId);
        return {
          uri: parsedUri.originalUri,
          mimeType: 'application/json',
          data: questData,
          metadata: {
            availableCount: questData.available.length,
            activeCount: questData.active ? 1 : 0,
            completedCount: questData.completed.length,
            lastUpdated: new Date()
          }
        };
        
      case 'conversations':
        const conversationHistory = await this.getConversationHistory(playerId);
        return {
          uri: parsedUri.originalUri,
          mimeType: 'application/json',
          data: conversationHistory,
          metadata: {
            messageCount: conversationHistory.messages.length,
            lastMessage: conversationHistory.lastMessage,
            participantCount: conversationHistory.participants.length
          }
        };
        
      default:
        throw new Error(`Unknown player resource: ${parsedUri.resourceType}`);
    }
  }
  
  private setupWebSocketListeners(): void {
    this.websocketManager.on('state_update', (update) => {
      this.handleStateUpdate(update);
    });
    
    this.websocketManager.on('quest_update', (update) => {
      this.handleQuestUpdate(update);
    });
    
    this.websocketManager.on('chat_message', (message) => {
      this.handleChatMessage(message);
    });
  }
  
  private handleStateUpdate(update: StateUpdate): void {
    const playerId = update.playerId;
    const stateUri = `myMCP://player/${playerId}/state`;
    
    // Invalidate cache
    this.resourceCache.delete(stateUri);
    
    // Notify subscribers
    this.notifySubscribers(stateUri, update.data);
  }
  
  private handleQuestUpdate(update: QuestUpdate): void {
    const playerId = update.playerId;
    const questUri = `myMCP://player/${playerId}/quests`;
    
    // Invalidate cache
    this.resourceCache.delete(questUri);
    
    // Notify subscribers
    this.notifySubscribers(questUri, update.questData);
  }
  
  private async notifySubscribers(uri: string, data: any): Promise<void> {
    const subscriptions = this.subscriptions.get(uri);
    if (!subscriptions) return;
    
    try {
      const content = await this.getResource(uri);
      
      for (const subscription of subscriptions) {
        try {
          subscription.callback(content);
        } catch (error) {
          console.error(`Error notifying subscriber ${subscription.id}:`, error);
        }
      }
    } catch (error) {
      console.error(`Failed to fetch updated resource ${uri}:`, error);
    }
  }
  
  private parseResourceUri(uri: string): ParsedResourceUri {
    const match = uri.match(/^myMCP:\/\/([^\/]+)\/(.+)$/);
    if (!match) {
      throw new Error(`Invalid myMCP URI: ${uri}`);
    }
    
    const [, category, path] = match;
    
    if (category === 'player') {
      const pathMatch = path.match(/^([^\/]+)\/(.+)$/);
      if (!pathMatch) {
        throw new Error(`Invalid player resource path: ${path}`);
      }
      
      const [, playerId, resourceType] = pathMatch;
      
      return {
        originalUri: uri,
        category,
        playerId,
        resourceType
      };
    }
    
    return {
      originalUri: uri,
      category,
      resourceType: path
    };
  }
  
  private isCacheExpired(cached: CachedResource): boolean {
    return Date.now() - cached.timestamp > this.cacheTimeout;
  }
  
  private generateETag(content: ResourceContent): string {
    // Simple ETag generation based on content hash
    const contentString = JSON.stringify(content.data);
    return Buffer.from(contentString).toString('base64').slice(0, 16);
  }
}

interface CachedResource {
  content: ResourceContent;
  timestamp: number;
  etag: string;
}

interface ResourceSubscription {
  id: string;
  callback: (content: ResourceContent) => void;
  uri: string;
}

interface ResourceContent {
  uri: string;
  mimeType: string;
  data: any;
  metadata: {
    [key: string]: any;
  };
}

interface ParsedResourceUri {
  originalUri: string;
  category: string;
  playerId?: string;
  resourceType: string;
}
```

---

## Tool Execution Engine

### Fantasy Tool Registry

```mermaid
graph TB
    subgraph "Tool Categories"
        A[Player Tools] --> A1[chat_with_bot]
        A --> A2[get_player_status]
        A --> A3[view_inventory]
        
        B[Quest Tools] --> B1[start_quest]
        B --> B2[complete_quest_step]
        B --> B3[get_quest_progress]
        B --> B4[abandon_quest]
        
        C[Learning Tools] --> C1[get_learning_analytics]
        C --> C2[request_hint]
        C --> C3[view_concept_map]
        
        D[Social Tools] --> D1[find_study_group]
        D --> D2[send_message]
        D --> D3[view_leaderboard]
        
        E[Admin Tools] --> E1[update_player_score]
        E --> E2[modify_quest]
        E --> E3[system_health_check]
    end
    
    subgraph "Execution Flow"
        F[Tool Call] --> G[Parameter Validation]
        G --> H[Permission Check]
        H --> I[Engine API Call]
        I --> J[Response Processing]
        J --> K[Format for MCP]
    end
    
    A1 --> F
    B1 --> F
    C1 --> F
    D1 --> F
    E1 --> F
    
    style F fill:#e3f2fd
    style I fill:#f3e5f5
    style K fill:#e8f5e8
```

### Tool Execution Implementation

```typescript
class ToolExecutionEngine {
  private tools: Map<string, ToolDefinition> = new Map();
  private executionHistory: ToolExecution[] = [];
  private permissionChecker: PermissionChecker;
  
  constructor(
    private engineClient: EngineAPIClient,
    private securityManager: SecurityManager
  ) {
    this.permissionChecker = new PermissionChecker(securityManager);
    this.registerDefaultTools();
  }
  
  private registerDefaultTools(): void {
    // Player interaction tools
    this.registerTool({
      name: "chat_with_bot",
      description: "Engage in conversation with the fantasy learning bot",
      category: "player",
      permissions: ["player", "admin"],
      inputSchema: {
        type: "object",
        properties: {
          message: {
            type: "string",
            description: "Your message to the bot",
            minLength: 1,
            maxLength: 1000
          },
          context: {
            type: "string",
            description: "Optional context for the conversation",
            enum: ["quest_help", "general", "learning_support"]
          }
        },
        required: ["message"]
      },
      executor: this.executeChatTool.bind(this)
    });
    
    this.registerTool({
      name: "start_quest",
      description: "Begin a new learning quest adventure",
      category: "quest",
      permissions: ["player", "admin"],
      inputSchema: {
        type: "object",
        properties: {
          quest_id: {
            type: "string",
            description: "ID of the quest to start",
            pattern: "^[a-zA-Z0-9_-]+$"
          },
          difficulty: {
            type: "string",
            description: "Preferred difficulty level",
            enum: ["easy", "normal", "hard", "expert"]
          }
        },
        required: ["quest_id"]
      },
      executor: this.executeStartQuestTool.bind(this)
    });
    
    this.registerTool({
      name: "get_learning_analytics",
      description: "View detailed learning progress and analytics",
      category: "learning",
      permissions: ["player", "admin", "teacher"],
      inputSchema: {
        type: "object",
        properties: {
          timeframe: {
            type: "string",
            description: "Time period for analytics",
            enum: ["day", "week", "month", "all"]
          },
          include_predictions: {
            type: "boolean",
            description: "Include predictive insights"
          }
        },
        required: []
      },
      executor: this.executeLearningAnalyticsTool.bind(this)
    });
    
    this.registerTool({
      name: "find_study_group",
      description: "Find or create a study group for collaborative learning",
      category: "social",
      permissions: ["player", "admin"],
      inputSchema: {
        type: "object",
        properties: {
          topic: {
            type: "string",
            description: "Learning topic or skill area"
          },
          skill_level: {
            type: "string",
            description: "Target skill level",
            enum: ["beginner", "intermediate", "advanced", "expert"]
          },
          max_members: {
            type: "number",
            description: "Maximum group size",
            minimum: 2,
            maximum: 10
          }
        },
        required: ["topic"]
      },
      executor: this.executeFindStudyGroupTool.bind(this)
    });
    
    // Admin tools
    this.registerTool({
      name: "system_health_check",
      description: "Perform comprehensive system health assessment",
      category: "admin",
      permissions: ["admin"],
      inputSchema: {
        type: "object",
        properties: {
          include_detailed_metrics: {
            type: "boolean",
            description: "Include detailed performance metrics"
          },
          check_integrations: {
            type: "boolean",
            description: "Test external integrations"
          }
        },
        required: []
      },
      executor: this.executeSystemHealthCheckTool.bind(this)
    });
  }
  
  async executeTool(
    name: string, 
    parameters: Record<string, any>, 
    context: ToolExecutionContext
  ): Promise<ToolCallResponse> {
    const execution: ToolExecution = {
      id: generateExecutionId(),
      toolName: name,
      parameters,
      context,
      startTime: new Date(),
      status: 'running'
    };
    
    try {
      // Get tool definition
      const tool = this.tools.get(name);
      if (!tool) {
        throw new ToolExecutionError(`Unknown tool: ${name}`);
      }
      
      // Validate permissions
      await this.permissionChecker.checkToolPermission(tool, context);
      
      // Validate parameters
      this.validateParameters(tool.inputSchema, parameters);
      
      // Execute tool
      const result = await tool.executor(parameters, context);
      
      execution.endTime = new Date();
      execution.status = 'completed';
      execution.result = result;
      
      // Store execution history
      this.executionHistory.push(execution);
      
      return {
        jsonrpc: "2.0",
        result: {
          content: result.content,
          isError: false
        }
      };
      
    } catch (error) {
      execution.endTime = new Date();
      execution.status = 'failed';
      execution.error = error.message;
      
      this.executionHistory.push(execution);
      
      return {
        jsonrpc: "2.0",
        result: {
          content: [{
            type: "text",
            text: `❌ Tool execution failed: ${error.message}`
          }],
          isError: true
        }
      };
    }
  }
  
  // Tool Executors
  private async executeChatTool(
    params: any, 
    context: ToolExecutionContext
  ): Promise<ToolResult> {
    const { message, context: chatContext } = params;
    const playerId = context.playerId || 'default-player';
    
    // Add context to message if specified
    const fullMessage = chatContext 
      ? `[Context: ${chatContext}] ${message}`
      : message;
    
    const response = await this.engineClient.executeAction(playerId, {
      type: 'CHAT',
      payload: { message: fullMessage },
      playerId
    });
    
    const botMessage = response.botResponse?.message || 'No response received';
    
    return {
      content: [{
        type: "text",
        text: `🤖 **Fantasy Bot Response:**\n\n${botMessage}`
      }],
      metadata: {
        conversationId: response.conversationId,
        messageId: response.botResponse?.id,
        timestamp: response.botResponse?.timestamp
      }
    };
  }
  
  private async executeStartQuestTool(
    params: any, 
    context: ToolExecutionContext
  ): Promise<ToolResult> {
    const { quest_id, difficulty } = params;
    const playerId = context.playerId || 'default-player';
    
    // Check if player has an active quest
    const gameState = await this.engineClient.getGameState(playerId);
    if (gameState.quests.active) {
      return {
        content: [{
          type: "text",
          text: `⚠️ You already have an active quest: "${gameState.quests.active.title}"\n\nComplete or abandon your current quest before starting a new one.`
        }]
      };
    }
    
    // Start the quest
    const response = await this.engineClient.executeAction(playerId, {
      type: 'START_QUEST',
      payload: { questId: quest_id },
      playerId
    });
    
    // Get quest details
    const questData = await this.engineClient.getQuests(playerId);
    const activeQuest = questData.active;
    
    if (activeQuest) {
      const stepsText = activeQuest.steps
        .map((step, index) => `${index + 1}. ${step.description}`)
        .join('\n');
      
      return {
        content: [{
          type: "text",
          text: `⚔️ **Quest Started Successfully!**\n\n**${activeQuest.title}**\n\n${activeQuest.description}\n\n**Learning Skill:** ${activeQuest.realWorldSkill}\n\n**Quest Steps:**\n${stepsText}\n\n**Potential Reward:** ${activeQuest.reward.score} points\n\n🎯 Your adventure begins now! Good luck, brave learner!`
        }]
      };
    } else {
      throw new ToolExecutionError('Quest was not started successfully');
    }
  }
  
  private async executeLearningAnalyticsTool(
    params: any, 
    context: ToolExecutionContext
  ): Promise<ToolResult> {
    const { timeframe = 'week', include_predictions = false } = params;
    const playerId = context.playerId || 'default-player';
    
    // Fetch analytics data from engine
    const analytics = await this.fetchLearningAnalytics(playerId, timeframe);
    
    let analyticsText = `📊 **Learning Analytics - ${timeframe.toUpperCase()}**\n\n`;
    
    analyticsText += `**Progress Summary:**\n`;
    analyticsText += `• Concepts Learned: ${analytics.conceptsLearned}\n`;
    analyticsText += `• Time Spent Learning: ${analytics.timeSpent} hours\n`;
    analyticsText += `• Quests Completed: ${analytics.questsCompleted}\n`;
    analyticsText += `• Success Rate: ${analytics.successRate}%\n\n`;
    
    analyticsText += `**Skill Development:**\n`;
    analytics.skillProgress.forEach(skill => {
      const progressBar = '█'.repeat(Math.floor(skill.proficiency / 10)) + 
                         '░'.repeat(10 - Math.floor(skill.proficiency / 10));
      analyticsText += `• ${skill.name}: ${progressBar} ${skill.proficiency}%\n`;
    });
    
    if (include_predictions && analytics.predictions) {
      analyticsText += `\n**Predictive Insights:**\n`;
      analyticsText += `• Estimated Time to Next Level: ${analytics.predictions.timeToNextLevel}\n`;
      analyticsText += `• Recommended Focus Areas: ${analytics.predictions.recommendedFocus.join(', ')}\n`;
      analyticsText += `• Learning Velocity: ${analytics.predictions.learningVelocity} concepts/week\n`;
    }
    
    return {
      content: [{
        type: "text",
        text: analyticsText
      }],
      metadata: {
        timeframe,
        generatedAt: new Date(),
        analyticsVersion: analytics.version
      }
    };
  }
  
  private async executeFindStudyGroupTool(
    params: any, 
    context: ToolExecutionContext
  ): Promise<ToolResult> {
    const { topic, skill_level = 'intermediate', max_members = 6 } = params;
    const playerId = context.playerId || 'default-player';
    
    // Find matching study groups
    const studyGroups = await this.findMatchingStudyGroups(topic, skill_level, max_members);
    
    if (studyGroups.length === 0) {
      return {
        content: [{
          type: "text",
          text: `🔍 **No Existing Study Groups Found**\n\nWould you like to create a new study group for "${topic}" at ${skill_level} level?\n\n**Benefits of Study Groups:**\n• Collaborative learning\n• Peer support and motivation\n• Shared knowledge and resources\n• Social learning experience\n\n*Use the "create_study_group" tool to start your own group!*`
        }]
      };
    }
    
    let groupsText = `👥 **Found ${studyGroups.length} Study Groups for "${topic}"**\n\n`;
    
    studyGroups.forEach((group, index) => {
      groupsText += `**${index + 1}. ${group.name}**\n`;
      groupsText += `• Skill Level: ${group.skillLevel}\n`;
      groupsText += `• Members: ${group.currentMembers}/${group.maxMembers}\n`;
      groupsText += `• Focus: ${group.focus}\n`;
      groupsText += `• Next Session: ${group.nextSession}\n`;
      groupsText += `• ID: ${group.id}\n\n`;
    });
    
    groupsText += `💡 To join a group, use: "join_study_group" with the group ID`;
    
    return {
      content: [{
        type: "text",
        text: groupsText
      }],
      metadata: {
        searchTopic: topic,
        skillLevel: skill_level,
        groupsFound: studyGroups.length
      }
    };
  }
  
  private async executeSystemHealthCheckTool(
    params: any, 
    context: ToolExecutionContext
  ): Promise<ToolResult> {
    const { include_detailed_metrics = false, check_integrations = false } = params;
    
    // Perform comprehensive health check
    const healthCheck = await this.engineClient.getHealth();
    
    let healthText = `🏥 **System Health Check Report**\n\n`;
    
    healthText += `**Overall Status:** ${healthCheck.status === 'healthy' ? '✅ HEALTHY' : '⚠️ ISSUES DETECTED'}\n`;
    healthText += `**Uptime:** ${healthCheck.uptime || 'Unknown'}\n`;
    healthText += `**Active Players:** ${healthCheck.activePlayers || 0}\n`;
    healthText += `**System Load:** ${healthCheck.systemLoad || 'Unknown'}\n\n`;
    
    if (healthCheck.components) {
      healthText += `**Component Status:**\n`;
      Object.entries(healthCheck.components).forEach(([component, status]) => {
        const icon = status === 'healthy' ? '✅' : '❌';
        healthText += `• ${component}: ${icon} ${status}\n`;
      });
      healthText += '\n';
    }
    
    if (include_detailed_metrics && healthCheck.metrics) {
      healthText += `**Performance Metrics:**\n`;
      healthText += `• Response Time: ${healthCheck.metrics.responseTime}ms\n`;
      healthText += `• Memory Usage: ${healthCheck.metrics.memoryUsage}%\n`;
      healthText += `• CPU Usage: ${healthCheck.metrics.cpuUsage}%\n`;
      healthText += `• Database Connections: ${healthCheck.metrics.dbConnections}\n\n`;
    }
    
    if (check_integrations && healthCheck.integrations) {
      healthText += `**Integration Status:**\n`;
      Object.entries(healthCheck.integrations).forEach(([integration, status]) => {
        const icon = status === 'connected' ? '🔗' : '❌';
        healthText += `• ${integration}: ${icon} ${status}\n`;
      });
    }
    
    return {
      content: [{
        type: "text",
        text: healthText
      }],
      metadata: {
        checkTime: new Date(),
        detailedMetrics: include_detailed_metrics,
        integrationsChecked: check_integrations,
        overallHealth: healthCheck.status
      }
    };
  }
  
  // Utility Methods
  private validateParameters(schema: any, parameters: Record<string, any>): void {
    // Basic JSON schema validation
    const required = schema.required || [];
    
    for (const field of required) {
      if (!(field in parameters)) {
        throw new ToolExecutionError(`Missing required parameter: ${field}`);
      }
    }
    
    for (const [key, value] of Object.entries(parameters)) {
      const fieldSchema = schema.properties[key];
      if (!fieldSchema) continue;
      
      // Type validation
      if (fieldSchema.type === 'string' && typeof value !== 'string') {
        throw new ToolExecutionError(`Parameter ${key} must be a string`);
      }
      
      if (fieldSchema.type === 'number' && typeof value !== 'number') {
        throw new ToolExecutionError(`Parameter ${key} must be a number`);
      }
      
      // Enum validation
      if (fieldSchema.enum && !fieldSchema.enum.includes(value)) {
        throw new ToolExecutionError(`Parameter ${key} must be one of: ${fieldSchema.enum.join(', ')}`);
      }
      
      // String length validation
      if (fieldSchema.minLength && value.length < fieldSchema.minLength) {
        throw new ToolExecutionError(`Parameter ${key} must be at least ${fieldSchema.minLength} characters`);
      }
      
      if (fieldSchema.maxLength && value.length > fieldSchema.maxLength) {
        throw new ToolExecutionError(`Parameter ${key} must be no more than ${fieldSchema.maxLength} characters`);
      }
    }
  }
  
  private registerTool(definition: ToolDefinition): void {
    this.tools.set(definition.name, definition);
  }
  
  private async fetchLearningAnalytics(playerId: string, timeframe: string): Promise<LearningAnalytics> {
    // This would fetch real analytics from the engine
    // For now, return mock data structure
    return {
      conceptsLearned: 15,
      timeSpent: 12.5,
      questsCompleted: 3,
      successRate: 87,
      skillProgress: [
        { name: 'Cryptography', proficiency: 75 },
        { name: 'Server Management', proficiency: 62 },
        { name: 'API Design', proficiency: 58 }
      ],
      predictions: {
        timeToNextLevel: '2 weeks',
        recommendedFocus: ['API Security', 'Database Optimization'],
        learningVelocity: 2.3
      },
      version: '1.0'
    };
  }
  
  private async findMatchingStudyGroups(
    topic: string, 
    skillLevel: string, 
    maxMembers: number
  ): Promise<StudyGroup[]> {
    // This would search real study groups from the engine
    // For now, return mock data
    return [
      {
        id: 'sg-crypto-001',
        name: 'Cryptography Masters',
        skillLevel: 'intermediate',
        currentMembers: 4,
        maxMembers: 6,
        focus: 'HMAC and digital signatures',
        nextSession: 'Tomorrow 7 PM PST'
      }
    ];
  }
}

interface ToolDefinition {
  name: string;
  description: string;
  category: string;
  permissions: string[];
  inputSchema: any;
  executor: (params: any, context: ToolExecutionContext) => Promise<ToolResult>;
}

interface ToolExecutionContext {
  playerId?: string;
  sessionId?: string;
  permissions: string[];
  clientInfo?: {
    name: string;
    version: string;
  };
}

interface ToolResult {
  content: ToolContent[];
  metadata?: Record<string, any>;
}

interface ToolExecution {
  id: string;
  toolName: string;
  parameters: Record<string, any>;
  context: ToolExecutionContext;
  startTime: Date;
  endTime?: Date;
  status: 'running' | 'completed' | 'failed';
  result?: ToolResult;
  error?: string;
}

interface LearningAnalytics {
  conceptsLearned: number;
  timeSpent: number;
  questsCompleted: number;
  successRate: number;
  skillProgress: SkillProgress[];
  predictions?: {
    timeToNextLevel: string;
    recommendedFocus: string[];
    learningVelocity: number;
  };
  version: string;
}

interface SkillProgress {
  name: string;
  proficiency: number;
}

interface StudyGroup {
  id: string;
  name: string;
  skillLevel: string;
  currentMembers: number;
  maxMembers: number;
  focus: string;
  nextSession: string;
}

class ToolExecutionError extends Error {
  constructor(message: string) {
    super(message);
    this.name = 'ToolExecutionError';
  }
}
```

---

## MCP Server Main Implementation

### Server Bootstrap and Lifecycle

```typescript
class MCPServer {
  private protocolHandler: MCPProtocolHandler;
  private stdioHandler: StdioHandler;
  private apiTranslation: APITranslationLayer;
  private resourceManager: ResourceManager;
  private toolEngine: ToolExecutionEngine;
  private websocketManager: WebSocketManager;
  private logger: Logger;
  private isInitialized: boolean = false;
  
  constructor(private config: MCPServerConfig) {
    this.logger = new Logger('MCPServer');
    this.setupComponents();
    this.setupSignalHandlers();
  }
  
  private setupComponents(): void {
    // Initialize WebSocket connection to engine
    this.websocketManager = new WebSocketManager(
      this.config.engineWebSocketUrl,
      this.handleWebSocketMessage.bind(this)
    );
    
    // Initialize API translation layer
    this.apiTranslation = new APITranslationLayer(
      this.config.engineBaseUrl,
      this.config.defaultPlayerId
    );
    
    // Initialize resource manager
    this.resourceManager = new ResourceManager(
      new EngineAPIClient(this.config.engineBaseUrl),
      this.websocketManager
    );
    
    // Initialize tool execution engine
    this.toolEngine = new ToolExecutionEngine(
      new EngineAPIClient(this.config.engineBaseUrl),
      new SecurityManager(this.config.security)
    );
    
    // Initialize protocol handler
    this.protocolHandler = new MCPProtocolHandler(
      this.apiTranslation,
      this.resourceManager,
      this.toolEngine
    );
    
    // Initialize stdio handler
    this.stdioHandler = new StdioHandler(
      this.protocolHandler,
      this.logger
    );
  }
  
  async start(): Promise<void> {
    try {
      this.logger.info('Starting myMCP Server...');
      
      // Test engine connectivity
      await this.testEngineConnectivity();
      
      // Connect to engine WebSocket
      await this.websocketManager.connect();
      
      // Initialize stdio communication
      this.stdioHandler.initialize();
      
      this.isInitialized = true;
      this.logger.info('🚀 myMCP Server started successfully');
      this.logger.info('Ready to receive MCP protocol messages via stdio');
      
      // Keep process alive
      this.keepAlive();
      
    } catch (error) {
      this.logger.error('Failed to start MCP Server:', error);
      process.exit(1);
    }
  }
  
  private async testEngineConnectivity(): Promise<void> {
    const maxRetries = 5;
    const retryDelay = 2000;
    
    for (let attempt = 1; attempt <= maxRetries; attempt++) {
      try {
        const client = new EngineAPIClient(this.config.engineBaseUrl);
        const health = await client.getHealth();
        
        if (health.status === 'healthy') {
          this.logger.info(`✅ Engine connectivity verified (attempt ${attempt})`);
          return;
        } else {
          throw new Error(`Engine unhealthy: ${health.status}`);
        }
        
      } catch (error) {
        this.logger.warn(`Engine connectivity test failed (attempt ${attempt}/${maxRetries}):`, error.message);
        
        if (attempt === maxRetries) {
          throw new Error(`Failed to connect to engine after ${maxRetries} attempts`);
        }
        
        await new Promise(resolve => setTimeout(resolve, retryDelay));
      }
    }
  }
  
  private handleWebSocketMessage(message: any): void {
    // Handle real-time updates from engine
    switch (message.type) {
      case 'STATE_UPDATE':
        this.resourceManager.handleStateUpdate(message.update);
        break;
        
      case 'QUEST_UPDATE':
        this.resourceManager.handleQuestUpdate(message.update);
        break;
        
      case 'CHAT_MESSAGE':
        this.resourceManager.handleChatMessage(message.message);
        break;
        
      case 'SYSTEM_NOTIFICATION':
        this.handleSystemNotification(message.notification);
        break;
        
      default:
        this.logger.debug('Unknown WebSocket message type:', message.type);
    }
  }
  
  private handleSystemNotification(notification: any): void {
    // Send MCP notification to client
    const mcpNotification: MCPMessage = {
      jsonrpc: "2.0",
      method: "notification",
      params: {
        type: notification.type,
        message: notification.message,
        timestamp: notification.timestamp,
        data: notification.data
      }
    };
    
    this.stdioHandler.sendMessage(mcpNotification);
  }
  
  private setupSignalHandlers(): void {
    const gracefulShutdown = async (signal: string) => {
      this.logger.info(`Received ${signal}, shutting down gracefully...`);
      
      try {
        // Close WebSocket connection
        await this.websocketManager.disconnect();
        
        // Send goodbye message if initialized
        if (this.isInitialized) {
          const goodbye: MCPMessage = {
            jsonrpc: "2.0",
            method: "goodbye",
            params: {
              reason: "Server shutdown",
              timestamp: new Date().toISOString()
            }
          };
          this.stdioHandler.sendMessage(goodbye);
        }
        
        this.logger.info('Graceful shutdown completed');
        process.exit(0);
        
      } catch (error) {
        this.logger.error('Error during shutdown:', error);
        process.exit(1);
      }
    };
    
    process.on('SIGINT', () => gracefulShutdown('SIGINT'));
    process.on('SIGTERM', () => gracefulShutdown('SIGTERM'));
    
    process.on('uncaughtException', (error) => {
      this.logger.error('Uncaught exception:', error);
      process.exit(1);
    });
    
    process.on('unhandledRejection', (reason, promise) => {
      this.logger.error('Unhandled rejection at:', promise, 'reason:', reason);
      process.exit(1);
    });
  }
  
  private keepAlive(): void {
    // Keep the process alive to handle stdio communication
    setInterval(() => {
      // Heartbeat or health check could go here
    }, 30000);
  }
}

interface MCPServerConfig {
  engineBaseUrl: string;
  engineWebSocketUrl: string;
  defaultPlayerId: string;
  security: SecurityConfig;
  logging: LoggingConfig;
}

interface SecurityConfig {
  enablePermissionChecks: boolean;
  allowedOrigins: string[];
  rateLimiting: {
    enabled: boolean;
    requestsPerMinute: number;
  };
}

interface LoggingConfig {
  level: 'debug' | 'info' | 'warn' | 'error';
  format: 'json' | 'text';
  destination: 'console' | 'file';
  filename?: string;
}
```

---

## Integration Testing and Validation

### Claude Desktop Integration Flow

```mermaid
sequenceDiagram
    participant User as User
    participant Claude as Claude Desktop
    participant MCP as myMCP Server
    participant Engine as myMCP Engine
    
    Note over User,Engine: Complete Integration Flow
    
    User->>Claude: "Help me learn cryptography"
    Claude->>MCP: stdio: initialize
    MCP-->>Claude: stdio: capabilities
    Claude->>MCP: stdio: resources/list
    MCP->>Engine: GET /api/state/user123
    Engine-->>MCP: Player state
    MCP-->>Claude: stdio: resource list
    
    Claude->>MCP: stdio: tools/list
    MCP-->>Claude: stdio: available tools
    
    Claude->>MCP: stdio: tools/call "start_quest"
    Note over Claude,MCP: quest_id: "hmac-security"
    MCP->>Engine: POST /api/actions/user123
    Note over MCP,Engine: START_QUEST action
    Engine-->>MCP: Quest started
    MCP-->>Claude: stdio: tool result
    
    Claude->>User: "I've started the Cryptomancer's Seal quest for you!"
    
    User->>Claude: "What's my current progress?"
    Claude->>MCP: stdio: resources/read
    Note over Claude,MCP: myMCP://player/user123/quests
    MCP->>Engine: GET /api/quests/user123
    Engine-->>MCP: Quest data
    MCP-->>Claude: stdio: quest progress
    Claude->>User: "You're on step 1 of 3..."
    
    User->>Claude: "I need help with hash functions"
    Claude->>MCP: stdio: tools/call "chat_with_bot"
    Note over Claude,MCP: message: "explain hash functions"
    MCP->>Engine: POST /api/actions/user123
    Note over MCP,Engine: CHAT action
    Engine-->>MCP: Bot response
    MCP-->>Claude: stdio: educational response
    Claude->>User: "Hash functions are..."
```

### Protocol Conformance Testing

```typescript
class MCPProtocolTester {
  private server: MCPServer;
  private testResults: TestResult[] = [];
  
  async runConformanceTests(): Promise<TestSuite> {
    const suite: TestSuite = {
      name: 'MCP Protocol Conformance',
      tests: [],
      passed: 0,
      failed: 0,
      startTime: new Date()
    };
    
    // Test initialization sequence
    suite.tests.push(await this.testInitialization());
    
    // Test resource operations
    suite.tests.push(await this.testResourceList());
    suite.tests.push(await this.testResourceRead());
    suite.tests.push(await this.testResourceSubscription());
    
    // Test tool operations
    suite.tests.push(await this.testToolList());
    suite.tests.push(await this.testToolExecution());
    
    // Test error handling
    suite.tests.push(await this.testErrorHandling());
    
    // Test notifications
    suite.tests.push(await this.testNotifications());
    
    // Calculate results
    suite.passed = suite.tests.filter(t => t.passed).length;
    suite.failed = suite.tests.filter(t => !t.passed).length;
    suite.endTime = new Date();
    
    return suite;
  }
  
  private async testInitialization(): Promise<TestResult> {
    const test: TestResult = {
      name: 'Protocol Initialization',
      passed: false,
      duration: 0,
      startTime: new Date()
    };
    
    try {
      // Send initialize request
      const initRequest: MCPMessage = {
        jsonrpc: "2.0",
        id: 1,
        method: "initialize",
        params: {
          protocolVersion: "2024-11-05",
          capabilities: {
            resources: { subscribe: true, listChanged: true },
            tools: { listChanged: true }
          },
          clientInfo: {
            name: "test-client",
            version: "1.0.0"
          }
        }
      };
      
      const response = await this.sendMessage(initRequest);
      
      // Validate response
      if (response.result && 
          response.result.protocolVersion &&
          response.result.capabilities &&
          response.result.serverInfo) {
        test.passed = true;
        test.details = 'Initialization successful';
      } else {
        test.error = 'Invalid initialization response structure';
      }
      
    } catch (error) {
      test.error = error.message;
    }
    
    test.endTime = new Date();
    test.duration = test.endTime.getTime() - test.startTime.getTime();
    
    return test;
  }
  
  private async testResourceList(): Promise<TestResult> {
    const test: TestResult = {
      name: 'Resource List Operation',
      passed: false,
      duration: 0,
      startTime: new Date()
    };
    
    try {
      const request: MCPMessage = {
        jsonrpc: "2.0",
        id: 2,
        method: "resources/list"
      };
      
      const response = await this.sendMessage(request);
      
      if (response.result && 
          Array.isArray(response.result.resources) &&
          response.result.resources.length > 0) {
        
        // Validate resource structure
        const firstResource = response.result.resources[0];
        if (firstResource.uri && firstResource.name && firstResource.description) {
          test.passed = true;
          test.details = `Found ${response.result.resources.length} resources`;
        } else {
          test.error = 'Invalid resource structure';
        }
      } else {
        test.error = 'Invalid resource list response';
      }
      
    } catch (error) {
      test.error = error.message;
    }
    
    test.endTime = new Date();
    test.duration = test.endTime.getTime() - test.startTime.getTime();
    
    return test;
  }
  
  private async testToolExecution(): Promise<TestResult> {
    const test: TestResult = {
      name: 'Tool Execution',
      passed: false,
      duration: 0,
      startTime: new Date()
    };
    
    try {
      const request: MCPMessage = {
        jsonrpc: "2.0",
        id: 3,
        method: "tools/call",
        params: {
          name: "chat_with_bot",
          arguments: {
            message: "Hello, this is a test message"
          }
        }
      };
      
      const response = await this.sendMessage(request);
      
      if (response.result && 
          Array.isArray(response.result.content) &&
          response.result.content.length > 0) {
        
        const content = response.result.content[0];
        if (content.type === 'text' && content.text) {
          test.passed = true;
          test.details = 'Tool executed successfully';
        } else {
          test.error = 'Invalid tool response content';
        }
      } else {
        test.error = 'Invalid tool execution response';
      }
      
    } catch (error) {
      test.error = error.message;
    }
    
    test.endTime = new Date();
    test.duration = test.endTime.getTime() - test.startTime.getTime();
    
    return test;
  }
  
  private async testErrorHandling(): Promise<TestResult> {
    const test: TestResult = {
      name: 'Error Handling',
      passed: false,
      duration: 0,
      startTime: new Date()
    };
    
    try {
      // Send invalid message
      const invalidRequest: MCPMessage = {
        jsonrpc: "2.0",
        id: 4,
        method: "nonexistent/method",
        params: {}
      };
      
      const response = await this.sendMessage(invalidRequest);
      
      // Should receive error response
      if (response.error && 
          response.error.code && 
          response.error.message) {
        test.passed = true;
        test.details = `Proper error handling: ${response.error.code} - ${response.error.message}`;
      } else {
        test.error = 'Server did not return proper error response';
      }
      
    } catch (error) {
      test.error = error.message;
    }
    
    test.endTime = new Date();
    test.duration = test.endTime.getTime() - test.startTime.getTime();
    
    return test;
  }
  
  private async sendMessage(message: MCPMessage): Promise<MCPMessage> {
    // Mock implementation - in real tests this would send via stdio
    // and wait for response
    return new Promise((resolve, reject) => {
      setTimeout(() => {
        // Mock response based on request
        if (message.method === 'initialize') {
          resolve({
            jsonrpc: "2.0",
            id: message.id,
            result: {
              protocolVersion: "2024-11-05",
              capabilities: {
                resources: { subscribe: true },
                tools: { listChanged: true }
              },
              serverInfo: {
                name: "myMCP-server",
                version: "1.0.0"
              }
            }
          });
        } else {
          reject(new Error('Test not implemented'));
        }
      }, 100);
    });
  }
}

interface TestSuite {
  name: string;
  tests: TestResult[];
  passed: number;
  failed: number;
  startTime: Date;
  endTime?: Date;
}

interface TestResult {
  name: string;
  passed: boolean;
  duration: number;
  startTime: Date;
  endTime?: Date;
  details?: string;
  error?: string;
}
```

---

## Deployment and Configuration

### Server Configuration Management

```typescript
class ConfigurationManager {
  private config: MCPServerConfig;
  private configPath: string;
  
  constructor(configPath?: string) {
    this.configPath = configPath || this.getDefaultConfigPath();
    this.loadConfiguration();
  }
  
  private getDefaultConfigPath(): string {
    const configDir = process.env.MCP_CONFIG_DIR || 
                     path.join(process.env.HOME || process.cwd(), '.mymcp');
    
    return path.join(configDir, 'mcp-server.json');
  }
  
  private loadConfiguration(): void {
    try {
      if (fs.existsSync(this.configPath)) {
        const configData = fs.readFileSync(this.configPath, 'utf8');
        this.config = JSON.parse(configData);
        this.validateConfiguration();
      } else {
        this.config = this.createDefaultConfiguration();
        this.saveConfiguration();
      }
    } catch (error) {
      console.error('Failed to load configuration:', error);
      this.config = this.createDefaultConfiguration();
    }
  }
  
  private createDefaultConfiguration(): MCPServerConfig {
    return {
      engineBaseUrl: process.env.MYMCP_ENGINE_URL || 'http://localhost:3000',
      engineWebSocketUrl: process.env.MYMCP_WS_URL || 'ws://localhost:3000',
      defaultPlayerId: process.env.MYMCP_PLAYER_ID || 'mcp-player-default',
      security: {
        enablePermissionChecks: true,
        allowedOrigins: ['claude-desktop', 'claude-web'],
        rateLimiting: {
          enabled: true,
          requestsPerMinute: 60
        }
      },
      logging: {
        level: (process.env.LOG_LEVEL as any) || 'info',
        format: 'json',
        destination: 'console'
      }
    };
  }
  
  private validateConfiguration(): void {
    const required = ['engineBaseUrl', 'engineWebSocketUrl', 'defaultPlayerId'];
    
    for (const field of required) {
      if (!this.config[field]) {
        throw new Error(`Missing required configuration field: ${field}`);
      }
    }
    
    // Validate URLs
    try {
      new URL(this.config.engineBaseUrl);
      new URL(this.config.engineWebSocketUrl);
    } catch (error) {
      throw new Error('Invalid URL in configuration');
    }
  }
  
  private saveConfiguration(): void {
    try {
      const configDir = path.dirname(this.configPath);
      if (!fs.existsSync(configDir)) {
        fs.mkdirSync(configDir, { recursive: true });
      }
      
      fs.writeFileSync(
        this.configPath, 
        JSON.stringify(this.config, null, 2)
      );
    } catch (error) {
      console.error('Failed to save configuration:', error);
    }
  }
  
  getConfiguration(): MCPServerConfig {
    return { ...this.config };
  }
  
  updateConfiguration(updates: Partial<MCPServerConfig>): void {
    this.config = { ...this.config, ...updates };
    this.validateConfiguration();
    this.saveConfiguration();
  }
}
```

### Server Launcher Script

```typescript
#!/usr/bin/env node

import { MCPServer } from './mcp-server';
import { ConfigurationManager } from './config-manager';
import { Logger } from './logger';

async function main() {
  const logger = new Logger('Launcher');
  
  try {
    // Parse command line arguments
    const args = process.argv.slice(2);
    const configPath = args.find(arg => arg.startsWith('--config='))?.split('=')[1];
    const debugMode = args.includes('--debug');
    
    // Load configuration
    const configManager = new ConfigurationManager(configPath);
    const config = configManager.getConfiguration();
    
    // Set debug mode
    if (debugMode) {
      config.logging.level = 'debug';
    }
    
    logger.info('🚀 Starting myMCP Server...');
    logger.info(`Engine URL: ${config.engineBaseUrl}`);
    logger.info(`WebSocket URL: ${config.engineWebSocketUrl}`);
    logger.info(`Default Player: ${config.defaultPlayerId}`);
    
    // Create and start server
    const server = new MCPServer(config);
    await server.start();
    
  } catch (error) {
    logger.error('Failed to start server:', error);
    process.exit(1);
  }
}

// Handle unhandled promises
process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled Rejection at:', promise, 'reason:', reason);
  process.exit(1);
});

// Start the server
main();
```

### Package.json and Scripts

```json
{
  "name": "@mymcp/mcpserver",
  "version": "1.0.0",
  "description": "MCP Server for myMCP Fantasy Learning System",
  "main": "dist/index.js",
  "bin": {
    "mymcp-server": "bin/mymcp-server.js"
  },
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js",
    "dev": "nodemon --exec \"npm run build && npm start\"",
    "test": "jest",
    "test:protocol": "npm run build && node dist/tests/protocol-conformance.js",
    "test:integration": "npm run build && node dist/tests/integration.js",
    "lint": "eslint src/**/*.ts",
    "clean": "rm -rf dist"
  },
  "dependencies": {
    "@mymcp/types": "file:../../shared/types",
    "ws": "^8.14.0",
    "axios": "^1.6.0",
    "uuid": "^9.0.0"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "@types/ws": "^8.5.0",
    "typescript": "^5.0.0",
    "jest": "^29.0.0",
    "nodemon": "^3.0.0",
    "eslint": "^8.0.0"
  },
  "keywords": [
    "mcp",
    "protocol",
    "claude",
    "ai",
    "learning",
    "education"
  ]
}
```

---

## Summary: Complete MCP Bridge Implementation

The myMCP Server implementation provides a comprehensive bridge between the Model Context Protocol ecosystem and the internal myMCP fantasy learning system. Key achievements include:

### 🔌 **Protocol Implementation**
- **Full MCP Compliance**: Complete implementation of MCP 2024-11-05 specification
- **stdio Communication**: Robust message parsing and error handling
- **JSON-RPC 2.0**: Proper message structure and validation
- **Real-time Updates**: WebSocket integration with notification support

### 🛠️ **Tool Integration**
- **Fantasy Learning Tools**: Chat, quest management, progress tracking
- **Administrative Tools**: System health, player management, analytics
- **Educational Tools**: Learning analytics, study groups, skill assessment
- **Extensible Architecture**: Plugin system for custom tool development

### 📋 **Resource Management**
- **Dynamic Resource Discovery**: Player state, quest data, conversation history
- **Subscription Support**: Real-time resource updates via WebSocket
- **Caching Strategy**: Efficient resource caching with TTL
- **Fantasy URI Scheme**: Intuitive myMCP:// resource addressing

### 🔒 **Security & Reliability**
- **Permission System**: Role-based access control for tools and resources
- **Rate Limiting**: Protection against abuse and overuse
- **Error Recovery**: Graceful handling of network and protocol errors
- **Audit Logging**: Comprehensive logging for troubleshooting

### 🔗 **Claude Desktop Integration**
- **Seamless Connection**: Direct integration with Claude Desktop MCP client
- **Context Preservation**: Maintains learning context across sessions
- **Educational Enhancement**: AI-powered learning assistance within fantasy framework
- **Multi-modal Support**: Text, structured data, and rich content responses

This implementation successfully bridges the gap between cutting-edge AI systems and immersive educational experiences, enabling Claude and other MCP-compatible systems to enhance the fantasy learning journey while maintaining technical accuracy and educational effectiveness.