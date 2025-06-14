# myMCP Engine: Complete Bootstrap to Control Loop Walkthrough

## Phase 1: Bootstrap Sequence (Engine Startup)

### 1.1 Module Loading & Compilation
```bash
npm run dev:engine
# Triggers: nodemon --exec "npm run build && node dist/index.js"
```

**TypeScript Compilation:**
- `src/index.ts` → `dist/index.js` (ES5/CommonJS)
- Type checking and module resolution
- Imports Express, WebSocket, Joi validation, UUID generation

**Reference**
 - https://expressjs.com/en/starter/hello-world.html
 - https://nodejs.org/en/learn/getting-started/websocket
 - https://joi.dev/api/?v=17.13.3
 - https://www.npmjs.com/package/uuid


### 1.2 Environment Initialization
```javascript
const app = express();
const PORT = process.env.PORT || 3000;
const DATA_DIR = join(process.cwd(), 'data');
const GAME_STATES_FILE = join(DATA_DIR, 'game-states.json');
```

**Directory Setup:**
- Creates `data/` directory if not exists
- Prepares for JSON-based persistence
- Sets up file paths for game state storage

### 1.3 Game State Cache Loading
```javascript
gameStatesCache = loadGameStates();
```

**Loading Process:**
1. **File Check**: `existsSync(GAME_STATES_FILE)`
2. **JSON Parse**: Reads and parses existing game states
3. **Date Conversion**: Converts ISO strings back to Date objects
   - `session.startTime`
   - `session.lastAction` 
   - `conversationHistory[].timestamp`
   - `metadata.lastUpdated`
4. **Cache Population**: Loads into in-memory `gameStatesCache`

**Current State (from actual file):**
- 5 existing players loaded: `default-player`, `test-player`, `test-hero`, `cli-player-1749619858127`, `test-play`
- Various progression states (scores 0-54321, different quest statuses)

### 1.4 Middleware Stack Setup
```javascript
app.use(helmet());           // Security headers
app.use(cors({               // Cross-origin requests
  origin: ['http://localhost:3001', 'http://localhost:5173'],
  credentials: true
}));
app.use(morgan('combined')); // HTTP logging
app.use(express.json({ limit: '10mb' })); // JSON parsing
```

### 1.5 Server & WebSocket Initialization
```javascript
const server = app.listen(PORT, () => {
  console.log(`🚀 myMCP Engine running on port ${PORT}`);
  // ... startup messages
});

const wss = new WebSocketServer({ server });
```

**Bootstrap Complete Output:**
```
🚀 myMCP Engine running on port 3000
🏥 Health check: http://localhost:3000/health
📡 API base: http://localhost:3000/api  
🎮 Game states: 5 loaded
⚡ Ready for lunch and learn action!
```

---

## Phase 2: Control Loop Iterations

### Iteration 1: New Player Bootstrap

**Scenario**: New player "adventure-seeker" runs `npm run dev:cli -- status`

**Request Flow:**
```http
GET /api/state/adventure-seeker
```

**Engine Processing:**
1. **Route Match**: `/api/state/:playerId?` handler triggered
2. **Cache Lookup**: `gameStatesCache['adventure-seeker']` → `undefined`
3. **Default State Creation**: 
   ```javascript
   gameState = createDefaultGameState('adventure-seeker');
   ```
4. **State Structure Created**:
   ```json
   {
     "player": {
       "id": "adventure-seeker",
       "name": "Hero", 
       "score": 0,
       "level": "novice",
       "status": "idle",
       "location": "town"
     },
     "quests": {
       "available": [
         "Council of Three Realms",
         "Dungeon Keeper's Vigil", 
         "Cryptomancer's Seal"
       ],
       "active": null,
       "completed": []
     },
     "inventory": { "items": [], "capacity": 10, "status": "empty" },
     "session": {
       "id": "uuid-generated",
       "startTime": "2025-06-13T...",
       "turnCount": 0,
       "conversationHistory": []
     }
   }
   ```

5. **Persistence**: 
   - Add to `gameStatesCache`
   - Call `saveGameStates()` → updates `game-states.json`

**Result**: New player successfully onboarded with default fantasy setup.

---

### Iteration 2: Quest Initiation

**Scenario**: Player starts timezone coordination quest

**CLI Command**: `npm run dev:cli -- start-quest global-meeting`

**Request Flow:**
```http
POST /api/actions/adventure-seeker
Content-Type: application/json

{
  "type": "START_QUEST",
  "payload": {"questId": "global-meeting"},
  "playerId": "adventure-seeker"
}
```

**Engine Processing:**
1. **Validation**: Joi schema validates action structure
2. **State Retrieval**: Load existing player state from cache
3. **Quest Processing**:
   ```javascript
   const quest = gameState.quests.available.find(q => q.id === questId);
   quest.status = 'active';
   gameState.quests.active = quest;
   gameState.quests.available = gameState.quests.available.filter(q => q.id !== questId);
   gameState.player.currentQuest = quest.id;
   gameState.player.status = 'in-quest';
   ```

4. **State Updates**:
   - `metadata.lastUpdated = new Date()`
   - `session.lastAction = new Date()`
   - `session.turnCount++`

5. **WebSocket Broadcast**:
   ```javascript
   broadcastStateUpdate(playerId, {
     type: 'PARTIAL_UPDATE',
     data: gameState
   });
   ```

**Result**: Player now actively pursuing "Council of Three Realms" quest (timezone coordination).

---

### Iteration 3: Interactive Chat

**Scenario**: Contextual conversation during quest

**CLI Command**: `npm run dev:cli -- chat -i "Hello, what should I do for my quest?"`

**Request Flow:**
```http
POST /api/actions/adventure-seeker

{
  "type": "CHAT",
  "payload": {"message": "Hello, what should I do for my quest?"},
  "playerId": "adventure-seeker"
}
```

**Engine Processing:**
1. **Message Storage**:
   ```javascript
   const message = {
     id: uuidv4(),
     timestamp: new Date(),
     sender: 'player',
     message: action.payload.message,
     type: 'chat'
   };
   gameState.session.conversationHistory.push(message);
   ```

2. **Bot Response Generation**:
   ```javascript
   // Context-aware: player has active quest
   if (gameState.quests.active && message.includes('quest')) {
     return `You are currently on the "${gameState.quests.active.title}" quest. ${gameState.quests.active.description}`;
   }
   ```

3. **Bot Message Storage**:
   ```javascript
   const botResponse = {
     id: uuidv4(),
     timestamp: new Date(),
     sender: 'bot',
     message: generateBotResponse(userMessage, gameState),
     type: 'chat'
   };
   ```

**Bot Response**: 
> "You are currently on the 'Council of Three Realms' quest. Unite allies from distant kingdoms to coordinate a grand council meeting."

**Result**: Contextual guidance that acknowledges current quest status.

---

### Iteration 4: Quest Step Progression

**Scenario**: Player completes "find-allies" step

**Request Flow:**
```http
POST /api/actions/adventure-seeker

{
  "type": "COMPLETE_QUEST_STEP",
  "payload": {"stepId": "find-allies"},
  "playerId": "adventure-seeker"
}
```

**Engine Processing:**
1. **Step Location**:
   ```javascript
   if (gameState.quests.active) {
     const step = gameState.quests.active.steps.find(s => s.id === stepId);
     step.completed = true;
   }
   ```

2. **Progress Update**:
   - ✅ **find-allies**: "Locate suitable allies in different time zones" 
   - ⬜ **coordinate-meeting**: "Find optimal meeting time for all parties"
   - ⬜ **confirm-attendance**: "Confirm all allies can attend the council"

**Result**: Measurable progress on timezone coordination learning objective.

---

### Iteration 5: Quest Completion & Rewards

**Scenario**: Player completes entire quest

**Request Flow:**
```http
POST /api/actions/adventure-seeker

{
  "type": "COMPLETE_QUEST",
  "payload": {},
  "playerId": "adventure-seeker"
}
```

**Engine Processing:**
1. **Quest Completion**:
   ```javascript
   const activeQuest = gameState.quests.active;
   activeQuest.status = 'completed';
   gameState.player.score += activeQuest.reward.score; // +100
   gameState.quests.completed.push(activeQuest);
   gameState.quests.active = null;
   ```

2. **Level Progression**:
   ```javascript
   // Auto-level based on score
   if (score >= 100) gameState.player.level = 'apprentice';
   ```

3. **Inventory Rewards**:
   ```javascript
   activeQuest.reward.items.forEach(item => {
     gameState.inventory.items.push({
       id: uuidv4(),
       name: item, // "Council Seal", "Diplomatic Medallion"
       description: `Reward from ${activeQuest.title}`,
       type: 'treasure'
     });
   });
   ```

**Final Player State:**
- **Score**: 100 (was 0)
- **Level**: apprentice (was novice)
- **Status**: idle (was in-quest)
- **Inventory**: 2 reward items
- **Progress**: 1 completed quest, 2 available remaining

---

## Control Loop Architecture Summary

### Data Flow Pattern
```
CLI Request → API Validation → State Retrieval → Game Logic → State Update → Persistence → WebSocket Broadcast → Response
```

### State Management Strategy
- **In-Memory Cache**: Fast access via `gameStatesCache[playerId]`
- **File Persistence**: JSON backup via `saveGameStates()`
- **Real-time Sync**: WebSocket broadcasts to connected clients
- **Date Handling**: Proper serialization/deserialization

### Game Logic Engine
- **Action Validation**: Joi schemas prevent invalid requests
- **State Transitions**: Quest status, player progression, inventory
- **Reward System**: Automatic scoring and item distribution
- **Level Progression**: Score-based advancement (0→100→500→1000)

### Scalability Considerations
- **Player Isolation**: Each player has independent game state
- **Session Management**: UUID-based session tracking
- **WebSocket Management**: Proper client cleanup and error handling
- **Database Ready**: Architecture supports migration from JSON to SQL/NoSQL

This control loop successfully demonstrates a complete adventure lifecycle: player onboarding → quest engagement → interactive guidance → skill progression → achievement rewards. The engine maintains persistent state while providing real-time updates, creating an engaging gamified learning experience.