# TASK-06: Tab Completion Implementation Guide

## Overview

This guide documents the complete implementation of intelligent shell tab completion for myMCP-cli that provides context-aware command suggestions by integrating with the engine's `/api/context/completions` endpoint. The completion system suggests different commands based on current game state (available spells, NPCs, quest items) and command context (root commands vs. subcommands).

## Architecture Overview

```
Shell Input → Completion Script → CLI Completion Handler → Engine API → Context-Aware Suggestions → Shell Display
```

### Component Integration
```
myMCP CLI ──┬─→ Completion Scripts (bash/zsh/powershell)
            │
            ├─→ myMCP Engine ←── /api/context/completions
            │      ↑
            └──────┘ Context-aware suggestion logic
```

---

## Phase 1: Engine API Enhancement

### 1.1 Enhanced Completion Endpoint

The existing `/api/context/completions/:playerId?` endpoint has been enhanced with sophisticated context-awareness:

**Enhanced API Request:**
```http
GET /api/context/completions/adventure-seeker?prefix=cast%20fi&context=spell&position=2
```

**Enhanced Response Structure:**
```json
{
  "success": true,
  "data": {
    "suggestions": [
      {
        "value": "fireball",
        "description": "Devastating fire magic",
        "type": "spell",
        "category": "combat",
        "available": true
      },
      {
        "value": "flame-shield", 
        "description": "Protective fire barrier",
        "type": "spell",
        "category": "defense",
        "available": false,
        "requirement": "Level 3+ required"
      }
    ],
    "context": {
      "commandContext": "spell",
      "playerLevel": "apprentice",
      "availableActions": ["cast", "use", "examine"],
      "currentLocation": "town"
    }
  },
  "timestamp": "2025-06-13T..."
}
```

### 1.2 Context-Aware Suggestion Logic

**Enhanced `generateCompletions()` function in engine:**

```typescript
function generateCompletions(
  prefix: string, 
  gameState: GameState, 
  context?: string, 
  position?: number
): CompletionSuggestion[] {
  const suggestions: CompletionSuggestion[] = [];
  const lowerPrefix = prefix.toLowerCase();
  
  // Parse command context from prefix
  const words = prefix.split(' ');
  const commandWord = words[0];
  const currentWord = words[words.length - 1];
  
  // Root commands (position 0)
  if (position === 0 || words.length <= 1) {
    const rootCommands = [
      { value: 'status', description: 'Show current game status', type: 'command' },
      { value: 'chat', description: 'Start interactive chat', type: 'command' },
      { value: 'start-quest', description: 'Begin a new quest', type: 'command' },
      { value: 'cast', description: 'Cast a spell', type: 'command' },
      { value: 'use', description: 'Use an item', type: 'command' },
      { value: 'examine', description: 'Examine objects or NPCs', type: 'command' },
      { value: 'travel', description: 'Travel to a location', type: 'command' },
      { value: 'inventory', description: 'Check your inventory', type: 'command' },
    ];
    
    suggestions.push(...rootCommands.filter(cmd => 
      cmd.value.toLowerCase().includes(lowerPrefix)
    ));
  }
  
  // Context-specific completions
  switch (commandWord) {
    case 'cast':
      suggestions.push(...getSpellCompletions(currentWord, gameState));
      break;
      
    case 'use':
      suggestions.push(...getItemCompletions(currentWord, gameState));
      break;
      
    case 'start-quest':
      suggestions.push(...getQuestCompletions(currentWord, gameState));
      break;
      
    case 'travel':
      suggestions.push(...getLocationCompletions(currentWord, gameState));
      break;
      
    case 'examine':
      suggestions.push(...getExaminableCompletions(currentWord, gameState));
      break;
      
    case 'chat':
      if (position > 1) {
        suggestions.push(...getChatTopicCompletions(currentWord, gameState));
      }
      break;
  }
  
  return suggestions.slice(0, 10); // Limit to 10 suggestions
}

function getSpellCompletions(prefix: string, gameState: GameState): CompletionSuggestion[] {
  const spells = [
    { name: 'fireball', level: 1, description: 'Launch a ball of fire' },
    { name: 'heal', level: 1, description: 'Restore health points' },
    { name: 'teleport', level: 2, description: 'Instant travel to known locations' },
    { name: 'shield', level: 1, description: 'Create protective barrier' },
    { name: 'flame-tornado', level: 3, description: 'Devastating whirlwind of fire' },
    { name: 'ice-shard', level: 2, description: 'Sharp projectile of ice' },
  ];
  
  return spells
    .filter(spell => spell.name.toLowerCase().includes(prefix.toLowerCase()))
    .map(spell => ({
      value: spell.name,
      description: spell.description,
      type: 'spell',
      category: 'magic',
      available: getPlayerLevel(gameState.player.level) >= spell.level,
      requirement: getPlayerLevel(gameState.player.level) < spell.level 
        ? `Level ${spell.level}+ required` 
        : undefined
    }));
}

function getItemCompletions(prefix: string, gameState: GameState): CompletionSuggestion[] {
  return gameState.inventory.items
    .filter(item => item.name.toLowerCase().includes(prefix.toLowerCase()))
    .map(item => ({
      value: item.name,
      description: item.description || 'Inventory item',
      type: 'item',
      category: item.type || 'misc',
      available: true
    }));
}

function getQuestCompletions(prefix: string, gameState: GameState): CompletionSuggestion[] {
  return gameState.quests.available
    .filter(quest => 
      quest.title.toLowerCase().includes(prefix.toLowerCase()) ||
      quest.id.toLowerCase().includes(prefix.toLowerCase())
    )
    .map(quest => ({
      value: quest.id,
      description: quest.title,
      type: 'quest',
      category: 'adventure',
      available: true,
      metadata: {
        difficulty: quest.reward.score > 100 ? 'hard' : 'normal',
        skill: quest.realWorldSkill
      }
    }));
}
```

---

## Phase 2: CLI Completion Integration

### 2.1 Completion Command Handler

**New CLI command for shell completion:**

```typescript
// Add to packages/cli/src/index.ts

program
  .command('completion')
  .description('Generate shell completion scripts and handle completion requests')
  .argument('[shell]', 'Shell type (bash, zsh, powershell)', 'bash')
  .option('--prefix <prefix>', 'Text prefix for completion')
  .option('--context <context>', 'Command context for completion')
  .option('--position <pos>', 'Cursor position in command', '0')
  .option('--install', 'Install completion script for current shell')
  .option('--uninstall', 'Remove completion script')
  .action(async (shell, options) => {
    if (options.install) {
      await installCompletionScript(shell);
      return;
    }
    
    if (options.uninstall) {
      await uninstallCompletionScript(shell);
      return;
    }
    
    if (options.prefix !== undefined) {
      await handleCompletionRequest(options.prefix, options.context, parseInt(options.position));
      return;
    }
    
    // Generate completion script
    await generateCompletionScript(shell);
  });

async function handleCompletionRequest(prefix: string, context?: string, position?: number) {
  try {
    const config = getConfig();
    const apiClient = createApiClient();
    
    const params = new URLSearchParams({
      prefix: prefix || '',
      ...(context && { context }),
      ...(position !== undefined && { position: position.toString() })
    });
    
    const response = await apiClient.get(`/context/completions/${config.playerId}?${params}`);
    const suggestions = response.data.data.suggestions || [];
    
    // Output suggestions for shell consumption
    suggestions.forEach((suggestion: any) => {
      if (suggestion.available !== false) {
        console.log(suggestion.value);
      }
    });
    
  } catch (error) {
    // Silent failure for completion - don't show errors to shell
    process.exit(0);
  }
}
```

### 2.2 Completion Script Generation

**Bash completion script generator:**

```typescript
async function generateCompletionScript(shell: string) {
  const scripts = {
    bash: generateBashCompletion(),
    zsh: generateZshCompletion(),
    powershell: generatePowerShellCompletion()
  };
  
  const script = scripts[shell as keyof typeof scripts];
  if (!script) {
    console.log(chalk.red(`❌ Unsupported shell: ${shell}`));
    return;
  }
  
  console.log(script);
}

function generateBashCompletion(): string {
  return `#!/bin/bash
# myMCP CLI bash completion script
# Generated by: mycli completion bash

_mycli_completion() {
    local cur prev words cword
    COMPREPLY=()
    cur="\${COMP_WORDS[COMP_CWORD]}"
    prev="\${COMP_WORDS[COMP_CWORD-1]}"
    words=("\${COMP_WORDS[@]}")
    cword=\${COMP_CWORD}
    
    # Build prefix from current command line
    local prefix=""
    if [ \$cword -gt 1 ]; then
        for ((i=1; i<cword; i++)); do
            prefix+="\${words[i]} "
        done
        prefix+="\$cur"
    else
        prefix="\$cur"
    fi
    
    # Get completions from mycli
    local suggestions
    suggestions=\$(mycli completion --prefix "\$prefix" --position "\$cword" 2>/dev/null)
    
    if [ -n "\$suggestions" ]; then
        COMPREPLY=( \$(compgen -W "\$suggestions" -- "\$cur") )
    else
        # Fallback to basic commands if API fails
        local commands="status get-score set-score chat start-quest quests history config completion"
        COMPREPLY=( \$(compgen -W "\$commands" -- "\$cur") )
    fi
}

# Register completion function
complete -F _mycli_completion mycli

# Also support 'mymcp' alias if it exists
if command -v mymcp &> /dev/null; then
    complete -F _mycli_completion mymcp
fi`;
}

function generateZshCompletion(): string {
  return `#compdef mycli
# myMCP CLI zsh completion script
# Generated by: mycli completion zsh

_mycli() {
    local context state line
    typeset -A opt_args
    
    local prefix="\${words[1,-2]}"
    local current="\${words[CURRENT]}"
    local position=\$((CURRENT - 1))
    
    # Build prefix string
    if [[ \$position -gt 0 ]]; then
        prefix="\${(j: :)words[2,CURRENT]}"
    else
        prefix="\$current"
    fi
    
    # Get completions from mycli
    local suggestions
    suggestions=(\${(f)"\$(mycli completion --prefix "\$prefix" --position "\$position" 2>/dev/null)"})
    
    if [[ \${#suggestions[@]} -gt 0 ]]; then
        _describe 'myMCP commands' suggestions
    else
        # Fallback completions
        local commands=(
            'status:Show current game status'
            'get-score:Get current player score'
            'set-score:Set player score'
            'chat:Start interactive chat'
            'start-quest:Begin a new quest'
            'quests:View quest status'
            'history:Show conversation history'
            'config:Configure CLI settings'
            'completion:Generate completion scripts'
        )
        _describe 'myMCP commands' commands
    fi
}

_mycli "\$@"`;
}

function generatePowerShellCompletion(): string {
  return `# myMCP CLI PowerShell completion script
# Generated by: mycli completion powershell

Register-ArgumentCompleter -Native -CommandName mycli -ScriptBlock {
    param(\$commandName, \$wordToComplete, \$cursorPosition)
    
    # Build command context
    \$commandElements = \$wordToComplete -split ' '
    \$prefix = if (\$commandElements.Length -gt 1) { 
        (\$commandElements[0..(\$commandElements.Length-2)] -join ' ') + ' ' + \$wordToComplete
    } else { 
        \$wordToComplete 
    }
    \$position = \$commandElements.Length - 1
    
    try {
        # Get completions from mycli
        \$suggestions = & mycli completion --prefix "\$prefix" --position "\$position" 2>\$null
        
        if (\$suggestions) {
            \$suggestions | ForEach-Object {
                [System.Management.Automation.CompletionResult]::new(\$_, \$_, 'ParameterValue', \$_)
            }
        } else {
            # Fallback completions
            \$commands = @('status', 'get-score', 'set-score', 'chat', 'start-quest', 'quests', 'history', 'config', 'completion')
            \$commands | Where-Object { \$_ -like "\$wordToComplete*" } | ForEach-Object {
                [System.Management.Automation.CompletionResult]::new(\$_, \$_, 'ParameterValue', \$_)
            }
        }
    } catch {
        # Silent failure
    }
}

# Also register for 'mymcp' alias if it exists
if (Get-Command mymcp -ErrorAction SilentlyContinue) {
    Register-ArgumentCompleter -Native -CommandName mymcp -ScriptBlock \$mycliCompletion
}`;
}
```

### 2.3 Installation and Setup Functions

```typescript
async function installCompletionScript(shell: string) {
  const homeDir = require('os').homedir();
  const configPaths = {
    bash: join(homeDir, '.bashrc'),
    zsh: join(homeDir, '.zshrc'),
    po