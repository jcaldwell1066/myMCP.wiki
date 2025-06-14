# TASK-07: LLM API Integration Implementation Guide

## Overview

This guide documents the complete implementation of Large Language Model (LLM) API integration into myMCP-engine to replace hard-coded bot responses with dynamic, context-aware narrative generation. The system generates varied responses based on player location, inventory, quest progress, and conversation history with intelligent caching to manage API costs.

## Architecture Overview

```
Player Input → Engine → NarrativeService → LLM API → Context-Aware Response → Player
                ↓            ↓                         ↑
            Game State   Prompt Builder           Response Cache
```

### Component Integration
```
myMCP Engine ──┬─→ NarrativeService ──→ LLM Providers (OpenAI/Anthropic)
               │        ↓                      ↓
               ├─→ Game State Context ──→ Prompt Templates
               │        ↓                      ↓  
               └─→ Response Cache ←────── Validated Responses
```

---

## Phase 1: Core Infrastructure

### 1.1 Environment Configuration

**Enhanced `.env` configuration:**
```bash
# LLM Provider Configuration
LLM_PROVIDER=openai              # openai, anthropic, or ollama
OPENAI_API_KEY=sk-...           # OpenAI API key
ANTHROPIC_API_KEY=sk-ant-...    # Anthropic API key
OLLAMA_BASE_URL=http://localhost:11434  # Local Ollama instance

# LLM Model Configuration
LLM_MODEL=gpt-3.5-turbo         # Model to use
LLM_MAX_TOKENS=500              # Maximum response length
LLM_TEMPERATURE=0.7             # Response creativity (0.0-1.0)

# Performance & Cost Control
LLM_CACHE_TTL=3600              # Cache responses for 1 hour
LLM_REQUEST_TIMEOUT=10000       # 10 second timeout
LLM_MAX_REQUESTS_PER_MINUTE=60  # Rate limiting
LLM_ENABLE_FALLBACK=true        # Use hardcoded responses on failure

# Response Quality Control
LLM_ENABLE_CONTENT_FILTER=true  # Filter inappropriate content
LLM_MAX_RESPONSE_LENGTH=1000    # Limit response length
LLM_ENABLE_CONTEXT_VALIDATION=true  # Validate context accuracy
```

### 1.2 Dependencies and Package Updates

**Enhanced `packages/engine/package.json`:**
```json
{
  "dependencies": {
    "@mymcp/types": "file:../../shared/types",
    "express": "^4.18.0",
    "cors": "^2.8.5",
    "helmet": "^7.0.0",
    "morgan": "^1.10.0",
    "ws": "^8.14.0",
    "uuid": "^9.0.0",
    "joi": "^17.11.0",
    "openai": "^4.20.0",
    "@anthropic-ai/sdk": "^0.9.0",
    "dotenv": "^16.3.0",
    "node-cache": "^5.1.2",
    "rate-limiter-flexible": "^3.0.0",
    "validator": "^13.11.0"
  }
}
```

### 1.3 Type Definitions

**Enhanced shared types (`shared/types/src/index.ts`):**
```typescript
// LLM Provider Types
export type LLMProvider = 'openai' | 'anthropic' | 'ollama';

export interface LLMConfig {
  provider: LLMProvider;
  model: string;
  maxTokens: number;
  temperature: number;
  timeout: number;
  enableFallback: boolean;
}

export interface NarrativeContext {
  player: Player;
  gameState: GameState;
  recentHistory: ChatMessage[];
  currentLocation: string;
  activeQuest?: Quest;
  inventory: InventoryItem[];
  timeOfDay: 'morning' | 'afternoon' | 'evening' | 'night';
  weatherMood: 'sunny' | 'cloudy' | 'rainy' | 'stormy' | 'mysterious';
}

export interface NarrativeRequest {
  type: 'chat' | 'quest-start' | 'quest-complete' | 'location-enter' | 'item-use' | 'action-result';
  input: string;
  context: NarrativeContext;
  style?: 'casual' | 'formal' | 'dramatic' | 'humorous';
  maxLength?: number;
}

export interface NarrativeResponse {
  text: string;
  metadata: {
    provider: LLMProvider;
    model: string;
    tokensUsed: number;
    responseTime: number;
    cached: boolean;
    confidence: number;
    contentFiltered: boolean;
  };
  suggestions?: string[];
  moodChange?: {
    from: string;
    to: string;
    reason: string;
  };
}

export interface LLMUsageStats {
  totalRequests: number;
  totalTokens: number;
  averageResponseTime: number;
  cacheHitRate: number;
  errorRate: number;
  estimatedCost: number;
}
```

---

## Phase 2: NarrativeService Implementation

### 2.1 Core NarrativeService Class

**`packages/engine/src/services/NarrativeService.ts`:**
```typescript
import OpenAI from 'openai';
import Anthropic from '@anthropic-ai/sdk';
import NodeCache from 'node-cache';
import { RateLimiterMemory } from 'rate-limiter-flexible';
import crypto from 'crypto';
import validator from 'validator';
import { 
  NarrativeRequest, 
  NarrativeResponse, 
  LLMConfig, 
  LLMUsageStats,
  GameState,
  ChatMessage
} from '@mymcp/types';

export class NarrativeService {
  private openai: OpenAI | null = null;
  private anthropic: Anthropic | null = null;
  private cache: NodeCache;
  private rateLimiter: RateLimiterMemory;
  private config: LLMConfig;
  private usageStats: LLMUsageStats;
  
  constructor(config: LLMConfig) {
    this.config = config;
    this.cache = new NodeCache({ 
      stdTTL: parseInt(process.env.LLM_CACHE_TTL || '3600'),
      maxKeys: 1000 
    });
    
    this.rateLimiter = new RateLimiterMemory({
      keyGenerator: () => 'llm-requests',
      points: parseInt(process.env.LLM_MAX_REQUESTS_PER_MINUTE || '60'),
      duration: 60,
    });
    
    this.usageStats = {
      totalRequests: 0,
      totalTokens: 0,
      averageResponseTime: 0,
      cacheHitRate: 0,
      errorRate: 0,
      estimatedCost: 0
    };
    
    this.initializeProviders();
  }
  
  private initializeProviders() {
    if (this.config.provider === 'openai' && process.env.OPENAI_API_KEY) {
      this.openai = new OpenAI({
        apiKey: process.env.OPENAI_API_KEY,
        timeout: this.config.timeout
      });
    }
    
    if (this.config.provider === 'anthropic' && process.env.ANTHROPIC_API_KEY) {
      this.anthropic = new Anthropic({
        apiKey: process.env.ANTHROPIC_API_KEY,
        timeout: this.config.timeout
      });
    }
  }
  
  async generateNarrative(request: NarrativeRequest): Promise<NarrativeResponse> {
    const startTime = Date.now();
    
    try {
      // Check rate limiting
      await this.rateLimiter.consume('llm-requests');
      
      // Generate cache key
      const cacheKey = this.generateCacheKey(request);
      
      // Check cache first
      const cached = this.cache.get<NarrativeResponse>(cacheKey);
      if (cached) {
        cached.metadata.cached = true;
        this.updateCacheHitRate(true);
        return cached;
      }
      
      // Build prompt based on request type and context
      const prompt = this.buildPrompt(request);
      
      // Generate response using configured provider
      const response = await this.callLLMProvider(prompt, request);
      
      // Validate and filter response
      const validatedResponse = await this.validateResponse(response, request);
      
      // Cache the response
      this.cache.set(cacheKey, validatedResponse);
      
      // Update usage statistics
      this.updateUsageStats(validatedResponse, Date.now() - startTime);
      this.updateCacheHitRate(false);
      
      return validatedResponse;
      
    } catch (error) {
      console.error('LLM generation failed:', error);
      
      if (this.config.enableFallback) {
        return this.generateFallbackResponse(request);
      }
      
      throw error;
    }
  }
  
  private buildPrompt(request: NarrativeRequest): string {
    const { type, input, context } = request;
    
    const basePrompt = `You are a wise and engaging fantasy game narrator for myMCP, a gamified learning system. Your role is to provide immersive, helpful responses that maintain the fantasy theme while being educational and encouraging.

GAME CONTEXT:
- Player: ${context.player.name} (Level ${context.player.level}, Score: ${context.player.score})
- Location: ${context.currentLocation}
- Status: ${context.player.status}
- Time: ${context.timeOfDay}, Weather: ${context.weatherMood}`;

    if (context.activeQuest) {
      basePrompt += `
- Current Quest: "${context.activeQuest.title}"
- Quest Progress: ${context.activeQuest.steps.filter(s => s.completed).length}/${context.activeQuest.steps.length} steps completed
- Real-world Skill: ${context.activeQuest.realWorldSkill}`;
    }

    if (context.inventory.length > 0) {
      basePrompt += `
- Inventory: ${context.inventory.map(item => item.name).join(', ')}`;
    }

    if (context.recentHistory.length > 0) {
      basePrompt += `
- Recent Conversation:`;
      context.recentHistory.slice(-3).forEach(msg => {
        basePrompt += `
  ${msg.sender}: ${msg.message}`;
      });
    }

    // Type-specific prompt templates
    const typePrompts = {
      'chat': `
The player said: "${input}"

Respond as a helpful fantasy narrator who:
- Maintains immersion with fantasy language and themes
- Provides practical guidance related to their current quest or status
- Encourages continued learning and exploration
- Keeps responses conversational and engaging (1-3 sentences)
- References their current context when relevant`,

      'quest-start': `
The player is starting the quest: "${context.activeQuest?.title}"

Provide an epic, motivating introduction that:
- Sets the fantasy scene dramatically
- Explains what they'll learn (${context.activeQuest?.realWorldSkill})
- Builds excitement for the adventure ahead
- Includes relevant world-building details
- Ends with encouragement to begin`,

      'quest-complete': `
The player has completed the quest: "${context.activeQuest?.title}"

Craft a triumphant completion message that:
- Celebrates their achievement with epic language
- Acknowledges the real skill they've mastered
- Describes their reward in fantasy terms
- Hints at future adventures awaiting
- Makes them feel genuinely accomplished`,

      'location-enter': `
The player has entered: ${context.currentLocation}

Describe the location with:
- Rich sensory details (sights, sounds, atmosphere)
- Fantasy elements that feel authentic
- Hints about what they can do here
- Connection to their current quest if relevant
- Invitin