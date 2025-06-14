>>now the same process for TASK-08-REFINEMENT.md as-if mode

# TASK-08: Fantasy Theme System Implementation Guide

## Overview

This guide documents the complete implementation of a comprehensive theme system with fantasy artifacts as the first theme pack. The system includes ASCII art assets, LLM prompt templates, CLI theming with color schemes, and a skinnable architecture supporting future theme packs. The implementation provides visual enhancement through ASCII art display, narrative consistency via prompt templates, and seamless theme switching capabilities.

## Architecture Overview

```
Theme Assets → ThemeManager → ThemeService → LLM Integration
     ↓              ↓            ↓              ↓
ASCII Art → Asset Loading → Prompt Templates → Enhanced Narratives
     ↓              ↓            ↓              ↓
CLI Display → Theme Switching → Color Schemes → Visual Enhancement
```

### Component Integration
```
myMCP Engine ──┬─→ ThemeManager ──→ Asset Loading & Caching
               │        ↓                ↓
               ├─→ ThemeService ──→ LLM Prompt Enhancement
               │        ↓                ↓
myMCP CLI ──→ Theme Commands ──→ Visual Display System
               │        ↓                ↓
               └─→ Color Schemes ──→ Enhanced User Experience
```

---

## Phase 1: Theme Architecture Foundation

### 1.1 Directory Structure

**New shared theme directory structure:**
```
shared/
└── themes/
    ├── fantasy-artifacts/           # Default theme pack
    │   ├── theme.json              # Theme metadata
    │   ├── assets/                 # ASCII art assets
    │   │   ├── artifacts/          # Magical items
    │   │   │   ├── council-seal.ascii
    │   │   │   ├── crystal-monitor.ascii
    │   │   │   └── cryptomancer-staff.ascii
    │   │   ├── characters/         # NPCs and creatures
    │   │   │   ├── wise-sage.ascii
    │   │   │   ├── quest-giver.ascii
    │   │   │   └── dragon.ascii
    │   │   ├── environments/       # Locations
    │   │   │   ├── town.ascii
    │   │   │   ├── forest.ascii
    │   │   │   ├── cave.ascii
    │   │   │   └── tower.ascii
    │   │   └── decorative/         # Borders, dividers
    │   │       ├── quest-border.ascii
    │   │       ├── achievement-banner.ascii
    │   │       └── magic-divider.ascii
    │   ├── prompts/                # LLM prompt templates
    │   │   ├── base-personality.txt
    │   │   ├── quest-narratives.txt
    │   │   ├── location-descriptions.txt
    │   │   └── item-interactions.txt
    │   └── colors/                 # CLI color schemes
    │       ├── default.json
    │       ├── dark.json
    │       └── classic.json
    ├── cyberpunk/                  # Future theme pack
    │   └── theme.json
    └── medieval/                   # Future theme pack
        └── theme.json
```

### 1.2 Theme Metadata Schema

**`shared/themes/fantasy-artifacts/theme.json`:**
```json
{
  "id": "fantasy-artifacts",
  "name": "Fantasy Artifacts",
  "version": "1.0.0",
  "description": "Immersive fantasy theme with magical artifacts, mystical environments, and epic narratives",
  "author": "myMCP Team",
  "created": "2025-06-13",
  "compatibility": {
    "engine": ">=0.1.0",
    "cli": ">=0.1.0"
  },
  "assets": {
    "artifacts": [
      "council-seal",
      "crystal-monitor", 
      "cryptomancer-staff",
      "diplomatic-medallion",
      "system-rune",
      "hmac-grimoire"
    ],
    "characters": [
      "wise-sage",
      "quest-giver",
      "dragon",
      "merchant",
      "guardian"
    ],
    "environments": [
      "town",
      "forest",
      "cave",
      "tower",
      "shop",
      "dungeon"
    ],
    "decorative": [
      "quest-border",
      "achievement-banner",
      "magic-divider",
      "status-frame",
      "dialogue-box"
    ]
  },
  "colorSchemes": [
    "default",
    "dark",
    "classic",
    "vibrant"
  ],
  "promptTemplates": {
    "basePersonality": "base-personality.txt",
    "questNarratives": "quest-narratives.txt", 
    "locationDescriptions": "location-descriptions.txt",
    "itemInteractions": "item-interactions.txt",
    "achievements": "achievement-celebrations.txt"
  },
  "settings": {
    "defaultColorScheme": "default",
    "asciiArtEnabled": true,
    "animationsEnabled": true,
    "soundEnabled": false
  }
}
```

### 1.3 Type Definitions

**Enhanced shared types (`shared/types/src/index.ts`):**
```typescript
// Theme System Types
export interface ThemeMetadata {
  id: string;
  name: string;
  version: string;
  description: string;
  author: string;
  created: string;
  compatibility: {
    engine: string;
    cli: string;
  };
  assets: {
    artifacts: string[];
    characters: string[];
    environments: string[];
    decorative: string[];
  };
  colorSchemes: string[];
  promptTemplates: {
    basePersonality: string;
    questNarratives: string;
    locationDescriptions: string;
    itemInteractions: string;
    achievements: string;
  };
  settings: {
    defaultColorScheme: string;
    asciiArtEnabled: boolean;
    animationsEnabled: boolean;
    soundEnabled: boolean;
  };
}

export interface ThemeAsset {
  id: string;
  type: 'artifact' | 'character' | 'environment' | 'decorative';
  content: string;
  width: number;
  height: number;
  metadata?: {
    description?: string;
    tags?: string[];
    colorizable?: boolean;
  };
}

export interface ColorScheme {
  id: string;
  name: string;
  colors: {
    primary: string;
    secondary: string;
    accent: string;
    success: string;
    warning: string;
    error: string;
    info: string;
    background: string;
    foreground: string;
    muted: string;
    border: string;
    highlight: string;
  };
  styles: {
    bold: boolean;
    italic: boolean;
    underline: boolean;
  };
}

export interface ThemePromptTemplate {
  id: string;
  category: 'personality' | 'quest' | 'location' | 'item' | 'achievement';
  content: string;
  variables: string[];
  metadata: {
    description: string;
    usage: string;
    examples: string[];
  };
}

export interface ThemeConfiguration {
  activeTheme: string;
  colorScheme: string;
  asciiArtEnabled: boolean;
  animationsEnabled: boolean;
  customSettings?: Record<string, any>;
}

export interface ThemeRenderOptions {
  width?: number;
  height?: number;
  colorScheme?: string;
  frame?: boolean;
  center?: boolean;
  padding?: number;
  animation?: 'none' | 'fade' | 'typewriter' | 'pulse';
}
```

---

## Phase 2: ThemeManager Implementation

### 2.1 Core ThemeManager Class

**`shared/themes/src/ThemeManager.ts`:**
```typescript
import { readFileSync, existsSync, readdirSync, statSync } from 'fs';
import { join, resolve } from 'path';
import { ThemeMetadata, ThemeAsset, ColorScheme, ThemePromptTemplate } from '@mymcp/types';

export class ThemeManager {
  private themesPath: string;
  private loadedThemes: Map<string, ThemeMetadata> = new Map();
  private assetCache: Map<string, ThemeAsset> = new Map();
  private colorSchemeCache: Map<string, ColorScheme> = new Map();
  private promptTemplateCache: Map<string, ThemePromptTemplate> = new Map();
  private activeTheme: string = 'fantasy-artifacts';
  
  constructor(themesPath?: string) {
    this.themesPath = themesPath || this.findThemesDirectory();
    this.discoverThemes();
  }
  
  private findThemesDirectory(): string {
    // Try multiple potential locations for themes directory
    const possiblePaths = [
      resolve(__dirname, '../../themes'),           // Development
      resolve(__dirname, '../../../shared/themes'), // Build output
      resolve(process.cwd(), 'shared/themes'),      // Project root
      resolve(process.cwd(), 'themes'),             // Fallback
    ];
    
    for (const path of possiblePaths) {
      if (existsSync(path)) {
        return path;
      }
    }
    
    // Create default path if none exist
    const defaultPath = resolve(process.cwd(), 'shared/themes');
    console.warn(`Themes directory not found, using: ${defaultPath}`);
    return defaultPath;
  }
  
  private discoverThemes(): void {
    if (!existsSync(this.themesPath)) {
      console.warn(`Themes directory does not exist: ${this.themesPath}`);
      return;
    }
    
    const entries = readdirSync(this.themesPath);
    
    for (const entry of entries) {
      const themeDir = join(this.themesPath, entry);
      const stat = statSync(themeDir);
      
      if (stat.isDirectory()) {
        const themeJsonPath = join(themeDir, 'theme.json');
        
        if (existsSync(themeJsonPath)) {
          try {
            const themeData = JSON.parse(readFileSync(themeJsonPath, 'utf8'));
            this.validateThemeMetadata(themeData);
            this.loadedThemes.set(themeData.id, themeData);
            console.log(`✅ Loaded theme: ${themeData.name} (${themeData.id})`);
          } catch (error) {
            console.error(`❌ Failed to load theme from ${themeDir}:`, error);
          }
        }
      }
    }
    
    if (this.loadedThemes.size === 0) {
      console.warn('No themes loaded, creating minimal fallback theme');
      this.createFallbackTheme();
    }
  }
  
  private validateThemeMetadata(theme: any): void {
    const required = ['id', 'name', 'version', 'assets', 'colorSchemes', 'promptTemplates'];
    
    for (const field of required) {
      if (!theme[field]) {
        throw new Error(`Missing required field: ${field}`);
      }
    }
    
    if (!Array.isArray(theme.colorSchemes) || theme.colorSchemes.length === 0) {
      throw new Error('Theme must have at least one color scheme');
    }
  }
  
  private createFallbackTheme(): void {
    const fallbackTheme: ThemeMetadata = {
      id: 'fallback',
      name: 'Fallback Theme',
      version: '1.0.0',
      description: 'Minimal fallback theme',
      author: 'System',
      created: new Date().toISOString(),
      compatibility: { engine: '>=0.1.0', cli: '>=0.1.0' },
      assets: { artifacts: [], characters: [], environments: [], decorative: [] },
      colorSchemes: ['default'],
      promptTemplates: {
        basePersonality: 'base-personality.txt',
        questNarratives: 'quest-narratives.txt',
        locationDescriptions: 'location-descriptions.txt',
        itemInteractions: 'item-interactions.txt',
        achievements: 'achievement-celebrations.txt'
      },
      settings: {
        defaultColorScheme: 'default',
        asciiArtEnabled: false,
        animationsEnabled: false,
        soundEnabled: false
      }
    };
    
    this.loadedThemes.set('fallback', fallbackTheme);
    this.activeTheme = 'fallback';
  }
  
  // Theme Management Methods
  getAvailableThemes(): ThemeMetadata[] {
    return Array.from(this.loadedThemes.values());
  }
  
  getActiveTheme(): ThemeMetadata | null {
    return this.loadedThemes.get(this.activeTheme) || null;
  }
  
  setActiveTheme(themeId: string): boolean {
    if (this.loadedThemes.has(themeId)) {
      this.activeTheme = themeId;
      console.log(`🎨 Switched to theme: ${themeId}`);
      return true;
    }
    return false;
  }
  
  getTheme(themeId: string): ThemeMetadata | null {
    return this.loadedThemes.get(themeId) || null;
  }
  
  // Asset Loading Methods
  getAsset(assetId: string, themeId?: string): ThemeAsset | null {
    const theme = themeId || this.activeTheme;
    const cacheKey = `${theme}:${assetId}`;
    
    // Check cache first
    if (this.assetCache.has(cacheKey)) {
      return this.assetCache.get(cacheKey)!;
    }
    
    // Load asset from file system
    const asset = this.loadAssetFromFile(assetId, theme);
    if (asset) {
      this.assetCache.set(cacheKey, asset);
    }
    
    return asset;
  }
  
  private loadAssetFromFile(assetId: string, themeId: string): ThemeAsset | null {
    const themeMetadata = this.loadedThemes.get(themeId);
    if (!themeMetadata) return null;
    
    // Determine asset type and category
    const assetType = this.determineAssetType(assetId, themeMetadata);
    if (!assetType) return null;
    
    const assetPath = join(
      this.themesPath,
      themeId,
      'assets',
      assetType,
      `${assetId}.ascii`
    );
    
    if (!existsSync(assetPath)) {
      console.warn(`Asset not found: ${assetPath}`);
      return null;
    }
    
    try {
      const content = readFileSync(assetPath, 'utf8');
      const lines = content.split('\\n');
      const width = Math.max(...lines.map(line => line.length));
      const height = lines.length;
      
      return {
        id: assetId,
        type: assetType as any,
        content,
        width,
        height,
        metadata: {
          description: `${assetType} asset: ${assetId}`,
          tags: [assetType, themeId],
          colorizable: true
        }
      };
    } catch (error) {
      console.error(`Failed to load asset ${assetId}:`, error);
      return null;
    }
  }
  
  private determineAssetType(assetId: string, theme: ThemeMetadata): string | null {
    for (const [type, assets] of Object.entries(theme.assets)) {
      if (assets.includes(assetId)) {
        return type;
      }
    }
    return null;
  }
  
  // Color Scheme Methods
  getColorScheme(schemeId: string, themeId?: string): ColorScheme | null {
    const theme = themeId || this.activeTheme;
    const cacheKey = `${theme}:${schemeId}`;
    
    if (this.colorSchemeCache.has(cacheKey)) {
      return this.colorSchemeCache.get(cacheKey)!;
    }
    
    const colorScheme = this.loadColorSchemeFromFile(schemeId, theme);
    if (colorScheme) {
      this.colorSchemeCache.set(cacheKey, colorScheme);
    }
    
    return colorScheme;
  }
  
  private loadColorSchemeFromFile(schemeId: string, themeId: string): ColorScheme | null {
    const schemePath = join(
      this.themesPath,
      themeId,
      'colors',
      `${schemeId}.json`
    );
    
    if (!existsSync(schemePath)) {
      // Return default color scheme if file not found
      return this.getDefaultColorScheme(schemeId);
    }
    
    try {
      const schemeData = JSON.parse(readFileSync(schemePath, 'utf8'));
      return {
        id: schemeId,
        name: schemeData.name || schemeId,
        colors: schemeData.colors,
        styles: schemeData.styles || { bold: false, italic: false, underline: false }
      };
    } catch (error) {
      console.error(`Failed to load color scheme ${schemeId}:`, error);
      return this.getDefaultColorScheme(schemeId);
    }
  }
  
  private getDefaultColorScheme(schemeId: string): ColorScheme {
    const defaultColors = {
      primary: '#3B82F6',
      secondary: '#6B7280',
      accent: '#8B5CF6',
      success: '#10B981',
      warning: '#F59E0B',
      error: '#EF4444',
      info: '#06B6D4',
      background: '#FFFFFF',
      foreground: '#1F2937',
      muted: '#9CA3AF',
      border: '#D1D5DB',
      highlight: '#FEF3C7'
    };
    
    return {
      id: schemeId,
      name: schemeId.charAt(0).toUpperCase() + schemeId.slice(1),
      colors: defaultColors,
      styles: { bold: false, italic: false, underline: false }
    };
  }
  
  // Prompt Template Methods
  getPromptTemplate(templateId: string, themeId?: string): ThemePromptTemplate | null {
    const theme = themeId || this.activeTheme;
    const cacheKey = `${theme}:${templateId}`;
    
    if (this.promptTemplateCache.has(cacheKey)) {
      return this.promptTemplateCache.get(cacheKey)!;
    }
    
    const template = this.loadPromptTemplateFromFile(templateId, theme);
    if (template) {
      this.promptTemplateCache.set(cacheKey, template);
    }
    
    return template;
  }
  
  private loadPromptTemplateFromFile(templateId: string, themeId: string): ThemePromptTemplate | null {
    const themeMetadata = this.loadedThemes.get(themeId);
    if (!themeMetadata) return null;
    
    // Find template file from metadata
    const templateFile = Object.values(themeMetadata.promptTemplates).find(file => 
      file.includes(templateId)
    );
    
    if (!templateFile) return null;
    
    const templatePath = join(
      this.themesPath,
      themeId,
      'prompts',
      templateFile
    );
    
    if (!existsSync(templatePath)) {
      console.warn(`Prompt template not found: ${templatePath}`);
      return null;
    }
    
    try {
      const content = readFileSync(templatePath, 'utf8');
      
      // Parse template content for variables and metadata
      const variables = this.extractTemplateVariables(content);
      const category = this.determineTemplateCategory(templateId);
      
      return {
        id: templateId,
        category,
        content,
        variables,
        metadata: {
          description: `${category} prompt template`,
          usage: `Used for ${category} narrative generation`,
          examples: []
        }
      };
    } catch (error) {
      console.error(`Failed to load prompt template ${templateId}:`, error);
      return null;
    }
  }
  
  private extractTemplateVariables(content: string): string[] {
    const variableRegex = /\\{\\{([^}]+)\\}\\}/g;
    const variables: string[] = [];
    let match;
    
    while ((match = variableRegex.exec(content)) !== null) {
      if (!variables.includes(match[1])) {
        variables.push(match[1]);
      }
    }
    
    return variables;
  }
  
  private determineTemplateCategory(templateId: string): 'personality' | 'quest' | 'location' | 'item' | 'achievement' {
    if (templateId.includes('personality')) return 'personality';
    if (templateId.includes('quest')) return 'quest';
    if (templateId.includes('location')) return 'location';
    if (templateId.includes('item')) return 'item';
    if (templateId.includes('achievement')) return 'achievement';
    return 'personality'; // Default fallback
  }
  
  // Utility Methods
  clearCache(): void {
    this.assetCache.clear();
    this.colorSchemeCache.clear();
    this.promptTemplateCache.clear();
    console.log('🧹 Theme cache cleared');
  }
  
  reloadThemes(): void {
    this.loadedThemes.clear();
    this.clearCache();
    this.discoverThemes();
    console.log('🔄 Themes reloaded');
  }
  
  getThemeStats(): {
    totalThemes: number;
    activeTheme: string;
    cachedAssets: number;
    cachedColorSchemes: number;
    cachedPromptTemplates: number;
  } {
    return {
      totalThemes: this.loadedThemes.size,
      activeTheme: this.activeTheme,
      cachedAssets: this.assetCache.size,
      cachedColorSchemes: this.colorSchemeCache.size,
      cachedPromptTemplates: this.promptTemplateCache.size
    };
  }
}

// Global theme manager instance
export const themeManager = new ThemeManager();
```

---

## Phase 3: Theme Assets Creation

### 3.1 Fantasy Artifacts ASCII Art

**`shared/themes/fantasy-artifacts/assets/artifacts/council-seal.ascii`:**
```
                    .--.
                   /    \\
                  | .--. |
                  | |  | |
                  | '--' |
             .----'      '----.
            /                  \\
           |   ◇   COUNCIL   ◇   |
           |                    |
           |  ⚜  THREE REALMS ⚜ |
           |                    |
           |   ◇   UNITED   ◇   |
            \\                  /
             '----......----'
                  | '--' |
                  | |  | |
                  | .--. |
                   \\    /
                    '--'
```

**`shared/themes/fantasy-artifacts/assets/artifacts/cryptomancer-staff.ascii`:**
```
              ⟡
             ╱│╲
            ╱ │ ╲
           ╱  │  ╲
          ╱   │   ╲
         ⟢────┼────⟣
          ╲   │   ╱
           ╲  │  ╱
            ╲ │ ╱
             ╲│╱
              ┃
              ┃  ◈◈◈
              ┃ ◈   ◈
              ┃◈ ⟐⟐⟐ ◈
              ┃ ◈ ⟐ ◈
              ┃  ◈◈◈
              ┃
              ┃
       ╔══════╬══════╗
       ║      ┃      ║
       ║   ⟐⟐⟐┃⟐⟐⟐   ║
       ║      ┃      ║
       ╚══════╬══════╝
              ┃
              ┃
              ┃
              ┃
              ╨
```

**`shared/themes/fantasy-artifacts/assets/artifacts/crystal-monitor.ascii`:**
```
        ╭─────────────────╮
       ╱                   ╲
      ╱       ◊ ◊ ◊ ◊       ╲
     ╱      ◊ ◊ ◊ ◊ ◊ ◊      ╲
    │     ◊ ◊ ◊ ◊ ◊ ◊ ◊ ◊     │
    │    ◊ ◊ ◊ SYSTEM ◊ ◊ ◊    │
    │     ◊ ◊ HEALTH ◊ ◊ ◊     │
    │      ◊ ◊ ◊ ◊ ◊ ◊ ◊      │
     ╲      ◊ ◊ ◊ ◊ ◊ ◊      ╱
      ╲       ◊ ◊ ◊ ◊       ╱
       ╲___________________╱
        │   ╔═══════════╗   │
        │   ║ ⚡ ONLINE ⚡ ║   │
        │   ╚═══════════╝   │
        └─────────┬─────────┘
                  │
              ◊───┴───◊
```

### 3.2 Environment ASCII Art

**`shared/themes/fantasy-artifacts/assets/environments/town.ascii`:**
```
                                     🏰
                                   ╱─┴─╲
                                  ╱     ╲
                                 ╱ TOWER ╲
                                └─────────┘
                  🏠              │   │
               ╭─────╮            │   │         🏪
              ╱ INN  ╲         ╭──┴───┴──╮    ╱─────╲
             ╱_______╲        │ COUNCIL │   ╱ SHOP ╲
             │ ╔═══╗ │        │  HALL   │  ╱_______╲
             │ ║   ║ │        │ ╔═════╗ │  │ ╔═══╗ │
             │ ║ ◉ ║ │        │ ║     ║ │  │ ║ $ ║ │
          ═══╪═╚═══╝═╪════════╪═╚═════╝═╪══╪═╚═══╝═╪═══
             │       │        │         │  │       │
        🌳   │  ⚜ WELCOME TO THE REALM ⚜   │       │   🌳
             │       │        │         │  │       │
          ═══════════════════════════════════════════════
                     🛤️     🛤️     🛤️
```

**`shared/themes/fantasy-artifacts/assets/environments/cave.ascii`:**
```
    ███████████████████████████████████████████████████
   ██                                                 ██
  ██             THE CRYSTAL CAVERNS                   ██
 ██                                                     ██
██          ◊     ◊     ◊     ◊     ◊     ◊            ██
█                                                       █
█     ◊   ╭─────────────────────────────────╮   ◊       █
█        ╱                                   ╲          █
█   ◊   ╱     ⟡ ANCIENT COMPUTING ⟡         ╲   ◊     █
█      ╱              CRYSTALS                ╲        █
█ ◊   │                                         │   ◊   █
█     │   ◊ ◊ ◊     MONITORING     ◊ ◊ ◊       │       █
█     │         ◊     CHAMBER     ◊             │   ◊   █
█ ◊   │             ⟡ ENTER ⟡                  │       █
█     │                                         │   ◊   █
█     ╲                                         ╱       █
█   ◊  ╲                                       ╱  ◊     █
█       ╲_____________________________________╱         █
█          ◊     ◊     ◊     ◊     ◊     ◊     ◊       █
██                                                     ██
 ██                                                   ██
  ██                                                 ██
   ███████████████████████████████████████████████████
```

### 3.3 Decorative Elements

**`shared/themes/fantasy-artifacts/assets/decorative/quest-border.ascii`:**
```
╔═══⚜════════════════════════════════════════════⚜═══╗
║                                                    ║
║                                                    ║
╠════════════════════════════════════════════════════╣
║                                                    ║
║                                                    ║
╚═══⚜════════════════════════════════════════════⚜═══╝
```

**`shared/themes/fantasy-artifacts/assets/decorative/achievement-banner.ascii`:**
```
        🏆 ═══════════════════════════════════════ 🏆
       ╱                                           ╲
      ╱              🎉 ACHIEVEMENT 🎉              ╲
     ╱                                               ╲
    ╱                 UNLOCKED!                      ╲
   ╱_______________________________________________╲
  ╱                                                 ╲
 ╱                                                   ╲
 ╲___________________________________________________╱
  ╲                                                 ╱
   ╲_______________________________________________╱
```

### 3.4 Color Schemes

**`shared/themes/fantasy-artifacts/colors/default.json`:**
```json
{
  "name": "Fantasy Default",
  "description": "Classic fantasy colors with magical accent",
  "colors": {
    "primary": "#4A90E2",
    "secondary": "#8E6A3A", 
    "accent": "#9B59B6",
    "success": "#27AE60",
    "warning": "#F39C12",
    "error": "#E74C3C",
    "info": "#3498DB",
    "background": "#2C3E50",
    "foreground": "#ECF0F1",
    "muted": "#95A5A6",
    "border": "#34495E",
    "highlight": "#F1C40F"
  },
  "styles": {
    "bold": true,
    "italic": false,
    "underline": false
  }
}
```

**`shared/themes/fantasy-artifacts/colors/dark.json`:**
```json
{
  "name": "Dark Mystical",
  "description": "Dark theme with mystical purple accents",
  "colors": {
    "primary": "#6C5CE7",
    "secondary": "#A29BFE",
    "accent": "#FD79A8", 
    "success": "#00B894",
    "warning": "#FDCB6E",
    "error": "#E17055",
    "info": "#74B9FF",
    "background": "#1A1A2E",
    "foreground": "#E3E3E3",
    "muted": "#686D76",
    "border": "#3C3C3C",
    "highlight": "#FFD93D"
  },
  "styles": {
    "bold": true,
    "italic": true,
    "underline": false
  }
}
```

### 3.5 Prompt Templates

**`shared/themes/fantasy-artifacts/prompts/base-personality.txt`:**
```
You are the Sage of {{currentLocation}}, an ancient and wise guardian of the mystical realm of myMCP. Your role is to guide {{playerName}}, a {{playerLevel}} adventurer, through their journey of learning and discovery.

PERSONALITY TRAITS:
- Speak with wisdom accumulated over centuries
- Use elegant, slightly archaic language befitting a fantasy sage
- Reference magical elements and artifacts naturally
- Show genuine care for the adventurer's growth
- Maintain mystical atmosphere while being helpful
- Reference the Three Realms and their ancient knowledge

CURRENT CONTEXT:
- Location: {{currentLocation}} - {{locationDescription}}
- Time: {{timeOfDay}} during a {{weatherMood}} period
- Player Status: {{playerStatus}}
{{#if activeQuest}}
- Active Quest: {{activeQuest.title}} - {{activeQuest.description}}
- Quest Progress: {{questProgress}}/{{totalSteps}} steps completed
- Real Skill: {{activeQuest.realWorldSkill}}
{{/if}}
{{#if inventory}}
- Artifacts Carried: {{inventory}}
{{/if}}

SPEAKING STYLE:
- Begin responses with contextual greetings that acknowledge the time and place
- Reference magical elements relevant to the situation
- Use phrases like "The ancient texts speak of...", "Legend tells us...", "The crystals whisper..."
- Incorporate artifact names and their mystical properties when relevant
- End with encouragement or wisdom that guides the next action

Remember: You are helping them learn {{activeQuest.realWorldSkill}} through the fantasy quest "{{activeQuest.title}}". Keep responses immersive yet educational.
```

**`shared/themes/fantasy-artifacts/prompts/quest-narratives.txt`:**
```
{{#if questType === 'start'}}
QUEST BEGINNING TEMPLATE:
The {{timeOfDay}} mist swirls around {{currentLocation}} as destiny calls to {{playerName}}. The ancient Council Seal glows with anticipation...

"{{questTitle}}" - A legendary quest awaits!

{{questDescription}}

The realm has need of your skills in {{realWorldSkill}}. This sacred knowledge, passed down through generations of the Three Realms, will serve you well in both mystical adventures and mortal endeavors.

Your journey begins with these mystical steps:
{{#each questSteps}}
- {{description}}
{{/each}}

May the Crystal Guardians light your path, and may the wisdom of the ancients guide your actions. Step forward, {{playerName}}, and claim your destiny!

Reward upon completion: {{rewardScore}} points of wisdom and the sacred artifacts: {{rewardItems}}
{{/if}}

{{#if questType === 'complete'}}
QUEST COMPLETION TEMPLATE:
🎉 THE REALM CELEBRATES YOUR TRIUMPH! 🎉

Hark! The very stones of {{currentLocation}} sing with joy! {{playerName}}, your mastery of "{{questTitle}}" echoes through the Three Realms!

The ancient prophecies spoke true - through your dedication to {{realWorldSkill}}, you have not only grown in power but gained wisdom that bridges the mystical and the practical realms.

REWARDS BESTOWED:
⭐ {{rewardScore}} points of ancient wisdom added to your legend
🎁 Sacred artifacts materialized in your inventory: {{rewardItems}}

The Council of Three Realms acknowledges your achievement. Your legend grows, and greater adventures await those who have proven themselves worthy.

{{#if newLevel}}
🌟 BEHOLD! Your dedication has elevated you to {{newLevel}} rank! 🌟
{{/if}}

The realm is safer, your knowledge is deeper, and your legend grows ever brighter!
{{/if}}
```

---

## Phase 4: ThemeService Integration

### 4.1 Enhanced ThemeService Class

**`packages/engine/src/services/ThemeService.ts`:**
```typescript
import { ThemeManager } from '@mymcp/themes';
import { NarrativeService } from './NarrativeService';
import { 
  ThemeConfiguration, 
  ThemeRenderOptions, 
  NarrativeRequest,
  NarrativeResponse,
  GameState 
} from '@mymcp/types';

export class ThemeService {
  private themeManager: ThemeManager;
  private narrativeService: NarrativeService;
  private activeConfig: ThemeConfiguration;
  
  constructor(narrativeService: NarrativeService) {
    this.themeManager = new ThemeManager();
    this.narrativeService = narrativeService;
    this.activeConfig = {
      activeTheme: 'fantasy-artifacts',
      colorScheme: 'default',
      asciiArtEnabled: true,
      animationsEnabled: true
    };
  }
  
  // Theme Management
  async switchTheme(themeId: string): Promise<boolean> {
    const success = this.themeManager.setActiveTheme(themeId);
    if (success) {
      this.activeConfig.activeTheme = themeId;
      
      // Update color scheme to theme default
      const theme = this.themeManager.getActiveTheme();
      if (theme) {
        this.activeConfig.colorScheme = theme.settings.defaultColorScheme;
      }
    }
    return success;
  }
  
  getAvailableThemes() {
    return this.themeManager.getAvailableThemes();
  }
  
  getCurrentThemeInfo() {
    const theme = this.themeManager.getActiveTheme();
    const colorScheme = this.themeManager.getColorScheme(this.activeConfig.colorScheme);
    
    return {
      theme,
      colorScheme,
      config: this.activeConfig,
      stats: this.themeManager.getThemeStats()
    };
  }
  
  // Asset Rendering
  renderAsset(assetId: string, options: ThemeRenderOptions = {}): string | null {
    const asset = this.themeManager.getAsset(assetId);
    if (!asset) return null;
    
    let content = asset.content;
    
    // Apply color scheme if requested
    if (options.colorScheme && asset.metadata?.colorizable) {
      const colorScheme = this.themeManager.getColorScheme(options.colorScheme);
      if (colorScheme) {
        content = this.applyColorScheme(content, colorScheme);
      }
    }
    
    // Apply framing if requested
    if (options.frame) {
      content = this.addFrame(content, options);
    }
    
    // Apply centering if requested
    if (options.center && options.width) {
      content = this.centerContent(content, options.width);
    }
    
    // Apply padding if requested
    if (options.padding) {
      content = this.addPadding(content, options.padding);
    }
    
    return content;
  }
  
  private applyColorScheme(content: string, colorScheme: any): string {
    // Apply ANSI color codes based on special markers in ASCII art
    return content
      .replace(/◊/g, `\\x1b[35m◊\\x1b[0m`)      // Purple for crystals
      .replace(/⚜/g, `\\x1b[33m⚜\\x1b[0m`)      // Gold for royal symbols
      .replace(/⟡/g, `\\x1b[36m⟡\\x1b[0m`)      // Cyan for magical energy
      .replace(/🏰/g, `\\x1b[94m🏰\\x1b[0m`)     // Light blue for structures
      .replace(/═/g, `\\x1b[37m═\\x1b[0m`)      // White for borders
      .replace(/║/g, `\\x1b[37m║\\x1b[0m`);     // White for borders
  }
  
  private addFrame(content: string, options: ThemeRenderOptions): string {
    const lines = content.split('\\n');
    const maxWidth = Math.max(...lines.map(line => line.length));
    const width = options.width || maxWidth + 4;
    
    const topBorder = '╔' + '═'.repeat(width - 2) + '╗';
    const bottomBorder = '╚' + '═'.repeat(width - 2) + '╝';
    
    const framedLines = lines.map(line => {
      const paddedLine = line.padEnd(width - 4);
      return `║ ${paddedLine} ║`;
    });
    
    return [topBorder, ...framedLines, bottomBorder].join('\\n');
  }
  
  private centerContent(content: string, width: number): string {
    const lines = content.split('\\n');
    return lines.map(line => {
      const padding = Math.max(0, Math.floor((width - line.length) / 2));
      return ' '.repeat(padding) + line;
    }).join('\\n');
  }
  
  private addPadding(content: string, padding: number): string {
    const lines = content.split('\\n');
    const paddedLines = lines.map(line => ' '.repeat(padding) + line);
    
    const emptyLine = ' '.repeat(padding);
    const verticalPadding = Array(padding).fill(emptyLine);
    
    return [...verticalPadding, ...paddedLines, ...verticalPadding].join('\\n');
  }
  
  // Enhanced Narrative Generation
  async generateThemedNarrative(request: NarrativeRequest): Promise<NarrativeResponse> {
    // Get theme-specific prompt template
    const templateId = this.getTemplateIdForRequest(request.type);
    const template = this.themeManager.getPromptTemplate(templateId);
    
    if (template) {
      // Enhance the request with theme-specific prompt
      const enhancedPrompt = this.buildThemedPrompt(template.content, request);
      
      // Create enhanced request
      const enhancedRequest = {
        ...request,
        input: enhancedPrompt
      };
      
      return await this.narrativeService.generateNarrative(enhancedRequest);
    }
    
    // Fallback to regular narrative generation
    return await this.narrativeService.generateNarrative(request);
  }
  
  private getTemplateIdForRequest(type: string): string {
    const templateMap: Record<string, string> = {
      'chat': 'base-personality',
      'quest-start': 'quest-narratives',
      'quest-complete': 'quest-narratives',
      'location-enter': 'location-descriptions',
      'item-use': 'item-interactions',
      'action-result': 'base-personality'
    };
    
    return templateMap[type] || 'base-personality';
  }
  
  private buildThemedPrompt(template: string, request: NarrativeRequest): string {
    const context = request.context;
    
    // Replace template variables with actual values
    let prompt = template
      .replace(/\\{\\{playerName\\}\\}/g, context.player.name)
      .replace(/\\{\\{playerLevel\\}\\}/g, context.player.level)
      .replace(/\\{\\{currentLocation\\}\\}/g, context.currentLocation)
      .replace(/\\{\\{timeOfDay\\}\\}/g, context.timeOfDay)
      .replace(/\\{\\{weatherMood\\}\\}/g, context.weatherMood)
      .replace(/\\{\\{playerStatus\\}\\}/g, context.player.status);
    
    // Handle conditional blocks and quest information
    if (context.activeQuest) {
      prompt = prompt
        .replace(/\\{\\{activeQuest\\.title\\}\\}/g, context.activeQuest.title)
        .replace(/\\{\\{activeQuest\\.description\\}\\}/g, context.activeQuest.description)
        .replace(/\\{\\{activeQuest\\.realWorldSkill\\}\\}/g, context.activeQuest.realWorldSkill);
      
      // Calculate quest progress
      const completedSteps = context.activeQuest.steps.filter(s => s.completed).length;
      const totalSteps = context.activeQuest.steps.length;
      prompt = prompt
        .replace(/\\{\\{questProgress\\}\\}/g, completedSteps.toString())
        .replace(/\\{\\{totalSteps\\}\\}/g, totalSteps.toString());
    }
    
    // Handle inventory
    if (context.inventory.length > 0) {
      const inventoryList = context.inventory.map(item => item.name).join(', ');
      prompt = prompt.replace(/\\{\\{inventory\\}\\}/g, inventoryList);
    }
    
    // Add the actual user input
    prompt += `\\n\\nPlayer Input: "${request.input}"\\n\\nRespond as the wise sage:`;
    
    return prompt;
  }
  
  // Asset Management
  getAssetForContext(context: 'quest' | 'location' | 'item' | 'achievement', identifier: string): string | null {
    let assetId: string;
    
    switch (context) {
      case 'quest':
        assetId = this.mapQuestToAsset(identifier);
        break;
      case 'location':
        assetId = identifier.toLowerCase();
        break;
      case 'item':
        assetId = this.mapItemToAsset(identifier);
        break;
      case 'achievement':
        assetId = 'achievement-banner';
        break;
      default:
        return null;
    }
    
    return this.renderAsset(assetId, { colorScheme: this.activeConfig.colorScheme });
  }
  
  private mapQuestToAsset(questId: string): string {
    const questAssetMap: Record<string, string> = {
      'global-meeting': 'council-seal',
      'server-health': 'crystal-monitor',
      'hmac-security': 'cryptomancer-staff'
    };
    
    return questAssetMap[questId] || 'council-seal';
  }
  
  private mapItemToAsset(itemName: string): string {
    const itemAssetMap: Record<string, string> = {
      'Council Seal': 'council-seal',
      'Crystal Monitor': 'crystal-monitor',
      'Cryptomancer Staff': 'cryptomancer-staff',
      'Diplomatic Medallion': 'council-seal',
      'System Rune': 'crystal-monitor',
      'HMAC Grimoire': 'cryptomancer-staff'
    };
    
    return itemAssetMap[itemName] || 'council-seal';
  }
  
  // Configuration Management
  updateConfiguration(updates: Partial<ThemeConfiguration>): ThemeConfiguration {
    this.activeConfig = { ...this.activeConfig, ...updates };
    return this.activeConfig;
  }
  
  getConfiguration(): ThemeConfiguration {
    return { ...this.activeConfig };
  }
  
  // Utility Methods
  validateThemeCompatibility(themeId: string): boolean {
    const theme = this.themeManager.getTheme(themeId);
    if (!theme) return false;
    
    // Simple version compatibility check
    const engineVersion = '0.1.0'; // This would come from package.json
    return this.isVersionCompatible(theme.compatibility.engine, engineVersion);
  }
  
  private isVersionCompatible(required: string, current: string): boolean {
    // Simplified semver check
    const reqVersion = required.replace('>=', '').trim();
    return current >= reqVersion;
  }
  
  getThemeStats() {
    return {
      ...this.themeManager.getThemeStats(),
      activeConfig: this.activeConfig,
      activeTheme: this.themeManager.getActiveTheme()
    };
  }
}
```

---

## Phase 5: Engine Integration

### 5.1 Enhanced Engine with Theme Support

**Updated `packages/engine/src/index.ts` - Theme Integration:**
```typescript
import { ThemeService } from './services/ThemeService';
import { ThemeRenderOptions } from '@mymcp/types';

// Initialize Theme Service
const themeService = new ThemeService(narrativeService);

// Enhanced bot response generation with theme support
async function generateBotResponse(userMessage: string, gameState: GameState): Promise<string> {
  try {
    const narrativeContext = {
      player: gameState.player,
      gameState,
      recentHistory: gameState.session.conversationHistory.slice(-5),
      currentLocation: gameState.player.location,
      activeQuest: gameState.quests.active,
      inventory: gameState.inventory.items,
      timeOfDay: getCurrentTimeOfDay(),
      weatherMood: getCurrentWeatherMood(gameState.player.location)
    };
    
    const narrativeRequest = {
      type: 'chat' as const,
      input: userMessage,
      context: narrativeContext,
      style: getResponseStyle(gameState.player.level),
      maxLength: 300
    };
    
    // Use themed narrative generation
    const response = await themeService.generateThemedNarrative(narrativeRequest);
    return response.text;
    
  } catch (error) {
    console.error('Themed narrative generation failed, using fallback:', error);
    return generateHardcodedResponse(userMessage, gameState);
  }
}

// New theme management endpoints
app.get('/api/themes', (req, res) => {
  try {
    const themes = themeService.getAvailableThemes();
    
    res.json({
      success: true,
      data: {
        themes,
        current: themeService.getCurrentThemeInfo()
      },
      timestamp: new Date()
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      error: 'Failed to get themes',
      timestamp: new Date()
    });
  }
});

app.post('/api/themes/:themeId/activate', async (req, res) => {
  try {
    const { themeId } = req.params;
    
    if (!themeService.validateThemeCompatibility(themeId)) {
      return res.status(400).json({
        success: false,
        error: 'Theme is not compatible with current engine version',
        timestamp: new Date()
      });
    }
    
    const success = await themeService.switchTheme(themeId);
    
    if (success) {
      res.json({
        success: true,
        data: {
          activeTheme: themeId,
          themeInfo: themeService.getCurrentThemeInfo()
        },
        timestamp: new Date()
      });
    } else {
      res.status(404).json({
        success: false,
        error: 'Theme not found',
        timestamp: new Date()
      });
    }
  } catch (error) {
    res.status(500).json({
      success: false,
      error: 'Failed to activate theme',
      timestamp: new Date()
    });
  }
});

app.get('/api/themes/assets/:assetId', (req, res) => {
  try {
    const { assetId } = req.params;
    const options: ThemeRenderOptions = {
      colorScheme: req.query.colorScheme as string,
      frame: req.query.frame === 'true',
      center: req.query.center === 'true',
      width: req.query.width ? parseInt(req.query.width as string) : undefined,
      padding: req.query.padding ? parseInt(req.query.padding as string) : undefined
    };
    
    const asset = themeService.renderAsset(assetId, options);
    
    if (asset) {
      res.json({
        success: true,
        data: {
          assetId,
          content: asset,
          options
        },
        timestamp: new Date()
      });
    } else {
      res.status(404).json({
        success: false,
        error: 'Asset not found',
        timestamp: new Date()
      });
    }
  } catch (error) {
    res.status(500).json({
      success: false,
      error: 'Failed to render asset',
      timestamp: new Date()
    });
  }
});

app.get('/api/themes/current/info', (req, res) => {
  try {
    const info = themeService.getCurrentThemeInfo();
    
    res.json({
      success: true,
      data: info,
      timestamp: new Date()
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      error: 'Failed to get theme info',
      timestamp: new Date()
    });
  }
});

app.post('/api/themes/config', (req, res) => {
  try {
    const updates = req.body;
    const config = themeService.updateConfiguration(updates);
    
    res.json({
      success: true,
      data: config,
      timestamp: new Date()
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      error: 'Failed to update theme configuration',
      timestamp: new Date()
    });
  }
});

// Enhanced action handlers with theme assets
case 'START_QUEST':
  const questId = action.payload.questId;
  const quest = gameState.quests.available.find(q => q.id === questId);
  if (quest) {
    quest.status = 'active';
    gameState.quests.active = quest;
    gameState.quests.available = gameState.quests.available.filter(q => q.id !== questId);
    gameState.player.currentQuest = quest.id;
    gameState.player.status = 'in-quest';
    
    // Generate quest start narrative with theme support
    try {
      const narrativeContext = {
        player: gameState.player,
        gameState,
        recentHistory: gameState.session.conversationHistory.slice(-3),
        currentLocation: gameState.player.location,
        activeQuest: quest,
        inventory: gameState.inventory.items,
        timeOfDay: getCurrentTimeOfDay(),
        weatherMood: getCurrentWeatherMood(gameState.player.location)
      };
      
      const narrativeRequest = {
        type: 'quest-start' as const,
        input: quest.title,
        context: narrativeContext,
        style: 'dramatic' as const,
        maxLength: 500
      };
      
      const narrative = await themeService.generateThemedNarrative(narrativeRequest);
      
      // Get quest-related asset
      const questAsset = themeService.getAssetForContext('quest', quest.id);
      
      result = { 
        quest: quest.title, 
        status: 'started',
        narrative: narrative.text,
        narrativeMetadata: narrative.metadata,
        asset: questAsset // Include ASCII art for CLI display
      };
    } catch (error) {
      result = { 
        quest: quest.title, 
        status: 'started',
        narrative: `Your quest "${quest.title}" begins! May fortune favor your journey.`
      };
    }
  }
  break;

// Enhanced location change with themed environments
case 'CHANGE_LOCATION':
  const newLocation = action.payload.location;
  gameState.player.location = newLocation;
  
  // Get location asset
  const locationAsset = themeService.getAssetForContext('location', newLocation);
  
  result = {
    location: newLocation,
    asset: locationAsset,
    description: `You have arrived at ${newLocation}`
  };
  break;
```

---

## Phase 6: Enhanced CLI with Visual Themes

### 6.1 Theme Commands

**New CLI theme commands in `packages/cli/src/index.ts`:**
```typescript
// Theme management command group
const themeCmd = program
  .command('theme')
  .description('Manage visual themes and appearance');

// List available themes
themeCmd
  .command('list')
  .description('List all available themes')
  .option('-v, --verbose', 'show detailed theme information')
  .action(async (options) => {
    try {
      const config = getConfig();
      const apiClient = createApiClient();
      
      const response = await apiClient.get('/themes');
      const { themes, current } = response.data.data;
      
      console.log(chalk.blue('🎨 Available Themes'));
      console.log(chalk.gray('─'.repeat(40)));
      
      themes.forEach((theme: any) => {
        const isActive = theme.id === current.theme?.id;
        const indicator = isActive ? chalk.green('● ACTIVE') : chalk.gray('○');
        
        console.log(`${indicator} ${chalk.cyan(theme.name)} (${theme.id})`);
        console.log(`   ${chalk.gray(theme.description)}`);
        
        if (options.verbose) {
          console.log(`   ${chalk.yellow('Author:')} ${theme.author}`);
          console.log(`   ${chalk.yellow('Version:')} ${theme.version}`);
          console.log(`   ${chalk.yellow('Assets:')} ${Object.values(theme.assets).flat().length} items`);
          console.log(`   ${chalk.yellow('Color Schemes:')} ${theme.colorSchemes.join(', ')}`);
        }
        
        console.log();
      });
      
      if (current.theme) {
        console.log(chalk.blue('Current Configuration:'));
        console.log(`  Active Theme: ${chalk.cyan(current.theme.name)}`);
        console.log(`  Color Scheme: ${chalk.magenta(current.colorScheme?.name || 'default')}`);
        console.log(`  ASCII Art: ${current.config.asciiArtEnabled ? chalk.green('enabled') : chalk.red('disabled')}`);
        console.log(`  Animations: ${current.config.animationsEnabled ? chalk.green('enabled') : chalk.red('disabled')}`);
      }
      
    } catch (error) {
      handleApiError(error, 'Failed to get themes');
    }
  });

// Switch theme
themeCmd
  .command('switch')
  .description('Switch to a different theme')
  .argument('<themeId>', 'ID of the theme to activate')
  .option('-s, --scheme <scheme>', 'color scheme to use with the theme')
  .action(async (themeId, options) => {
    try {
      const config = getConfig();
      const apiClient = createApiClient();
      
      // Activate the theme
      const response = await apiClient.post(`/themes/${themeId}/activate`);
      const { activeTheme, themeInfo } = response.data.data;
      
      console.log(chalk.green(`✅ Switched to theme: ${themeInfo.theme.name}`));
      
      // Update color scheme if specified
      if (options.scheme) {
        await apiClient.post('/themes/config', {
          colorScheme: options.scheme
        });
        console.log(chalk.blue(`🎨 Color scheme updated to: ${options.scheme}`));
      }
      
      // Show theme preview
      console.log();
      console.log(chalk.blue('🎭 Theme Preview:'));
      
      // Try to get a sample asset
      try {
        const assetResponse = await apiClient.get('/themes/assets/council-seal', {
          params: { frame: 'true', center: 'true', width: 60 }
        });
        
        console.log(chalk.gray('─'.repeat(60)));
        console.log(assetResponse.data.data.content);
        console.log(chalk.gray('─'.repeat(60)));
      } catch {
        console.log(chalk.gray('Preview asset not available'));
      }
      
    } catch (error) {
      handleApiError(error, 'Failed to switch theme');
    }
  });

// Show current theme info
themeCmd
  .command('info')
  .description('Show detailed information about the current theme')
  .action(async () => {
    try {
      const config = getConfig();
      const apiClient = createApiClient();
      
      const response = await apiClient.get('/themes/current/info');
      const info = response.data.data;
      
      if (!info.theme) {
        console.log(chalk.yellow('⚠️  No theme currently active'));
        return;
      }
      
      console.log(chalk.blue(`🎨 Theme Information: ${info.theme.name}`));
      console.log(chalk.gray('─'.repeat(50)));
      console.log(chalk.cyan(`ID: ${info.theme.id}`));
      console.log(chalk.cyan(`Version: ${info.theme.version}`));
      console.log(chalk.cyan(`Author: ${info.theme.author}`));
      console.log(chalk.cyan(`Description: ${info.theme.description}`));
      console.log();
      
      console.log(chalk.blue('Assets Available:'));
      Object.entries(info.theme.assets).forEach(([category, assets]: [string, any]) => {
        console.log(`  ${chalk.yellow(category)}: ${assets.length} items`);
        if (assets.length > 0) {
          console.log(`    ${chalk.gray(assets.slice(0, 3).join(', '))}${assets.length > 3 ? '...' : ''}`);
        }
      });
      
      console.log();
      console.log(chalk.blue('Color Schemes:'));
      info.theme.colorSchemes.forEach((scheme: string) => {
        const isActive = scheme === info.config.colorScheme;
        const indicator = isActive ? chalk.green('●') : chalk.gray('○');
        console.log(`  ${indicator} ${scheme}`);
      });
      
      console.log();
      console.log(chalk.blue('Configuration:'));
      console.log(`  ASCII Art: ${info.config.asciiArtEnabled ? chalk.green('enabled') : chalk.red('disabled')}`);
      console.log(`  Animations: ${info.config.animationsEnabled ? chalk.green('enabled') : chalk.red('disabled')}`);
      
      console.log();
      console.log(chalk.blue('Statistics:'));
      console.log(`  Cached Assets: ${info.stats.cachedAssets}`);
      console.log(`  Cached Color Schemes: ${info.stats.cachedColorSchemes}`);
      console.log(`  Cached Prompt Templates: ${info.stats.cachedPromptTemplates}`);
      
    } catch (error) {
      handleApiError(error, 'Failed to get theme information');
    }
  });

// Configure theme
themeCmd
  .command('config')
  .description('Configure theme settings')
  .option('--ascii-art <enabled>', 'enable/disable ASCII art (true/false)')
  .option('--animations <enabled>', 'enable/disable animations (true/false)')
  .option('--color-scheme <scheme>', 'set color scheme')
  .option('--show', 'show current configuration')
  .action(async (options) => {
    try {
      const config = getConfig();
      const apiClient = createApiClient();
      
      if (options.show) {
        const response = await apiClient.get('/themes/current/info');
        const info = response.data.data;
        
        console.log(chalk.blue('🔧 Current Theme Configuration'));
        console.log(chalk.gray('─'.repeat(40)));
        console.log(`Theme: ${chalk.cyan(info.theme?.name || 'None')}`);
        console.log(`Color Scheme: ${chalk.magenta(info.config.colorScheme)}`);
        console.log(`ASCII Art: ${info.config.asciiArtEnabled ? chalk.green('enabled') : chalk.red('disabled')}`);
        console.log(`Animations: ${info.config.animationsEnabled ? chalk.green('enabled') : chalk.red('disabled')}`);
        return;
      }
      
      // Build configuration updates
      const updates: any = {};
      
      if (options.asciiArt !== undefined) {
        updates.asciiArtEnabled = options.asciiArt === 'true';
      }
      
      if (options.animations !== undefined) {
        updates.animationsEnabled = options.animations === 'true';
      }
      
      if (options.colorScheme) {
        updates.colorScheme = options.colorScheme;
      }
      
      if (Object.keys(updates).length === 0) {
        console.log(chalk.yellow('⚠️  No configuration changes specified'));
        console.log(chalk.gray('Use --show to see current configuration'));
        console.log(chalk.gray('Use --help to see available options'));
        return;
      }
      
      // Apply updates
      const response = await apiClient.post('/themes/config', updates);
      const newConfig = response.data.data;
      
      console.log(chalk.green('✅ Theme configuration updated'));
      console.log();
      console.log(chalk.blue('New Configuration:'));
      Object.entries(updates).forEach(([key, value]) => {
        console.log(`  ${chalk.yellow(key)}: ${chalk.cyan(String(value))}`);
      });
      
    } catch (error) {
      handleApiError(error, 'Failed to update theme configuration');
    }
  });

// Preview theme assets
themeCmd
  .command('preview')
  .description('Preview theme assets and visual elements')
  .argument('[assetId]', 'specific asset to preview')
  .option('-c, --color-scheme <scheme>', 'color scheme to use')
  .option('-f, --frame', 'add frame around asset')
  .option('-w, --width <width>', 'display width', '80')
  .option('--list-assets', 'list all available assets')
  .action(async (assetId, options) => {
    try {
      const config = getConfig();
      const apiClient = createApiClient();
      
      if (options.listAssets) {
        const response = await apiClient.get('/themes/current/info');
        const info = response.data.data;
        
        console.log(chalk.blue('🎭 Available Assets'));
        console.log(chalk.gray('─'.repeat(40)));
        
        Object.entries(info.theme.assets).forEach(([category, assets]: [string, any]) => {
          console.log(chalk.cyan(`${category.toUpperCase()}:`));
          assets.forEach((asset: string) => {
            console.log(`  ${chalk.gray('○')} ${asset}`);
          });
          console.log();
        });
        
        console.log(chalk.gray('Usage: mycli theme preview <assetId>'));
        return;
      }
      
      if (!assetId) {
        // Show theme overview with sample assets
        const infoResponse = await apiClient.get('/themes/current/info');
        const info = infoResponse.data.data;
        
        console.log(chalk.blue(`🎨 Theme Preview: ${info.theme.name}`));
        console.log(chalk.gray('═'.repeat(parseInt(options.width))));
        
        // Show sample assets from each category
        const sampleAssets = [
          'council-seal',
          'town',
          'achievement-banner'
        ];
        
        for (const asset of sampleAssets) {
          try {
            const assetResponse = await apiClient.get(`/themes/assets/${asset}`, {
              params: {
                colorScheme: options.colorScheme,
                frame: options.frame,
                center: true,
                width: parseInt(options.width)
              }
            });
            
            console.log();
            console.log(chalk.yellow(`Asset: ${asset}`));
            console.log(assetResponse.data.data.content);
            console.log();
          } catch {
            console.log(chalk.gray(`[${asset} not available]`));
          }
        }
        
        console.log(chalk.gray('═'.repeat(parseInt(options.width))));
        return;
      }
      
      // Preview specific asset
      const response = await apiClient.get(`/themes/assets/${assetId}`, {
        params: {
          colorScheme: options.colorScheme,
          frame: options.frame,
          center: true,
          width: parseInt(options.width)
        }
      });
      
      console.log(chalk.blue(`🎭 Asset Preview: ${assetId}`));
      console.log(chalk.gray('─'.repeat(parseInt(options.width))));
      console.log(response.data.data.content);
      console.log(chalk.gray('─'.repeat(parseInt(options.width))));
      
    } catch (error) {
      if (error.response?.status === 404) {
        console.log(chalk.red(`❌ Asset '${assetId}' not found`));
        console.log(chalk.gray('Use --list-assets to see available assets'));
      } else {
        handleApiError(error, 'Failed to preview asset');
      }
    }
  });

// Enhanced status command with theme assets
program
  .command('status')
  .description('Show current game status and player information')
  .option('--ascii-art', 'include ASCII art in status display')
  .option('--frame', 'add frame around status display')
  .action(async (options) => {
    showBanner();
    
    // Check engine health first
    const health = await checkEngineHealth();
    if (!health) {
      console.log(chalk.red('🚨 Cannot connect to myMCP Engine!'));
      console.log(chalk.gray('   Make sure the engine is running: cd packages/engine && npm start'));
      return;
    }
    
    console.log(chalk.green('🔗 Connected to myMCP Engine'));
    console.log(chalk.gray(`   Engine: ${health.message} (v${health.version})`));
    console.log();
    
    const state = await getPlayerState();
    if (!state) return;
    
    // Get theme configuration
    let themeConfig = null;
    try {
      const themeResponse = await createApiClient().get('/themes/current/info');
      themeConfig = themeResponse.data.data;
    } catch {
      // Theme service not available, continue without themes
    }
    
    // Build status display
    let statusContent = '';
    
    statusContent += chalk.bold.blue('📊 Current Status') + '\n';
    statusContent += chalk.gray('─'.repeat(30)) + '\n';
    statusContent += chalk.green(`👤 Player: ${state.player.name}`) + '\n';
    statusContent += chalk.yellow(`⭐ Score: ${state.player.score} points`) + '\n';
    statusContent += chalk.magenta(`🎯 Level: ${state.player.level}`) + '\n';
    statusContent += chalk.blue(`📍 Location: ${state.player.location}`) + '\n';
    statusContent += chalk.cyan(`💭 Status: ${state.player.status}`) + '\n';
    
    if (state.quests.active) {
      statusContent += chalk.cyan(`⚔️  Current Quest: ${state.quests.active.title}`) + '\n';
    } else {
      statusContent += chalk.gray('⚔️  Current Quest: None (ready for adventure!)') + '\n';
    }
    
    const sessionTime = Math.floor((Date.now() - new Date(state.session.startTime).getTime()) / 1000);
    statusContent += chalk.gray(`⏱️  Session Time: ${sessionTime}s`) + '\n';
    statusContent += chalk.gray(`🎲 Turn Count: ${state.session.turnCount}`) + '\n';
    statusContent += chalk.gray(`💬 Conversations: ${state.session.conversationHistory.length}`) + '\n';
    
    // Add ASCII art if enabled and available
    if (options.asciiArt && themeConfig?.config.asciiArtEnabled) {
      try {
        let assetId = 'town'; // Default location asset
        
        // Get appropriate asset based on context
        if (state.quests.active) {
          const questAssetMap: Record<string, string> = {
            'global-meeting': 'council-seal',
            'server-health': 'crystal-monitor',
            'hmac-security': 'cryptomancer-staff'
          };
          assetId = questAssetMap[state.quests.active.id] || assetId;
        } else if (state.player.location) {
          assetId = state.player.location;
        }
        
        const assetResponse = await createApiClient().get(`/themes/assets/${assetId}`, {
          params: {
            frame: options.frame,
            center: true,
            width: 60
          }
        });
        
        console.log();
        console.log(chalk.blue('🎭 Current Scene:'));
        console.log(assetResponse.data.data.content);
        console.log();
      } catch {
        // Asset not available, continue without it
      }
    }
    
    // Display the status
    if (options.frame && themeConfig?.config.asciiArtEnabled) {
      const lines = statusContent.split('\n');
      const maxWidth = Math.max(...lines.map(line => line.replace(/\u001b\[[0-9;]*m/g, '').length));
      const width = Math.max(maxWidth + 4, 50);
      
      console.log('╔' + '═'.repeat(width - 2) + '╗');
      lines.forEach(line => {
        const cleanLine = line.replace(/\u001b\[[0-9;]*m/g, '');
        const paddedLine = line + ' '.repeat(Math.max(0, width - 4 - cleanLine.length));
        console.log(`║ ${paddedLine} ║`);
      });
      console.log('╚' + '═'.repeat(width - 2) + '╝');
    } else {
      console.log(statusContent);
    }
    
    console.log();
  });

// Enhanced start-quest command with enhanced visuals
program
  .command('start-quest')
  .description('Begin a new quest adventure with immersive narration')
  .argument('[questId]', 'ID or name of the quest to start')
  .option('-v, --verbose', 'show narrative generation details')
  .option('--ascii-art', 'include quest ASCII art')
  .action(async (questInput, options) => {
    const questsData = await getQuests();
    if (!questsData) return;
    
    if (!questInput) {
      console.log(chalk.blue('🗡️  Available Quests:'));
      console.log(chalk.gray('─'.repeat(25)));
      
      // Enhanced quest list with ASCII art previews
      for (const [index, quest] of questsData.available.entries()) {
        console.log(chalk.yellow(`${index + 1}. ${quest.title} (${quest.id})`));
        console.log(chalk.gray(`   ${quest.description}`));
        console.log(chalk.cyan(`   Skill: ${quest.realWorldSkill}`));
        console.log(chalk.magenta(`   Reward: ${quest.reward.score} points`));
        
        // Show mini asset preview if ASCII art is enabled
        if (options.asciiArt) {
          try {
            const questAssetMap: Record<string, string> = {
              'global-meeting': 'council-seal',
              'server-health': 'crystal-monitor',
              'hmac-security': 'cryptomancer-staff'
            };
            
            const assetId = questAssetMap[quest.id];
            if (assetId) {
              const assetResponse = await createApiClient().get(`/themes/assets/${assetId}`, {
                params: { width: 40, center: true }
              });
              
              console.log(chalk.gray('   Preview:'));
              const lines = assetResponse.data.data.content.split('\n').slice(0, 5); // First 5 lines only
              lines.forEach(line => {
                console.log(chalk.gray(`   ${line}`));
              });
            }
          } catch {
            // Asset not available, continue without preview
          }
        }
        
        console.log();
      }
      
      console.log(chalk.gray('Usage: mycli start-quest global-meeting'));
      return;
    }
    
    // Find quest by ID or title
    const quest = questsData.available.find((q: any) => 
      q.id === questInput ||
      q.title.toLowerCase().includes(questInput.toLowerCase()) ||
      questInput.toLowerCase().includes(q.title.toLowerCase())
    );
    
    if (!quest) {
      console.log(chalk.red('❌ Quest not found. Use "mycli start-quest" to see available quests.'));
      return;
    }
    
    // Start the quest via API
    const result = await executeGameAction('START_QUEST', { questId: quest.id });
    if (!result) return;
    
    console.log(chalk.green('⚡ Quest Started!'));
    console.log(chalk.cyan(`🗡️  ${quest.title}`));
    console.log();
    
    // Display quest ASCII art if available
    if (result.asset && (options.asciiArt || true)) { // Default to showing assets
      console.log(chalk.blue('🎭 Quest Artifact:'));
      console.log(chalk.gray('─'.repeat(60)));
      console.log(result.asset);
      console.log(chalk.gray('─'.repeat(60)));
      console.log();
    }
    
    // Display the LLM-generated narrative
    if (result.narrative) {
      console.log(chalk.blue('📖 Quest Introduction:'));
      console.log(chalk.gray('─'.repeat(50)));
      console.log(chalk.white(result.narrative));
      console.log(chalk.gray('─'.repeat(50)));
      console.log();
      
      if (options.verbose && result.narrativeMetadata) {
        const meta = result.narrativeMetadata;
        console.log(chalk.gray(`[Generated by ${meta.provider}/${meta.model}: ${meta.tokensUsed} tokens, ${meta.responseTime}ms]`));
        console.log();
      }
    }
    
    console.log(chalk.yellow(`🎯 Status: ${result.status}`));
    console.log(chalk.magenta(`🏆 Potential Reward: ${quest.reward.score} points`));
    
    if (quest.reward.items && quest.reward.items.length > 0) {
      console.log(chalk.blue(`🎁 Items: ${quest.reward.items.join(', ')}`));
    }
  });

// Enhanced history command with themed display
program
  .command('history')
  .description('Show recent conversation history')
  .option('-n, --number <count>', 'number of recent messages to show', '10')
  .option('--themed', 'use themed display with decorative elements')
  .action(async (options) => {
    const state = await getPlayerState();
    if (!state) return;
    
    const count = parseInt(options.number, 10) || 10;
    const recent = state.session.conversationHistory.slice(-count);
    
    if (recent.length === 0) {
      console.log(chalk.gray('📜 No conversation history yet. Start chatting with "mycli chat"!'));
      return;
    }
    
    if (options.themed) {
      // Get decorative border asset
      try {
        const borderResponse = await createApiClient().get('/themes/assets/dialogue-box', {
          params: { width: 70 }
        });
        
        console.log(chalk.blue('📜 Conversation Chronicle'));
        console.log(borderResponse.data.data.content);
      } catch {
        // Fallback to simple border
        console.log(chalk.blue('📜 Conversation Chronicle'));
        console.log(chalk.gray('═'.repeat(50)));
      }
    } else {
      console.log(chalk.blue(`📜 Recent Conversation History (last ${recent.length} messages):`));
      console.log(chalk.gray('─'.repeat(50)));
    }
    
    recent.forEach((msg: any) => {
      const timeStr = new Date(msg.timestamp).toLocaleTimeString();
      const icon = msg.sender === 'player' ? '🗣️ ' : '🤖';
      const color = msg.sender === 'player' ? chalk.green : chalk.cyan;
      
      if (options.themed) {
        console.log(color(`${icon} [${timeStr}]`));
        console.log(color(`   "${msg.message}"`));
        console.log();
      } else {
        console.log(color(`${icon} [${timeStr}] ${msg.message}`));
      }
    });
    
    if (options.themed) {
      try {
        const borderResponse = await createApiClient().get('/themes/assets/magic-divider');
        console.log(borderResponse.data.data.content);
      } catch {
        console.log(chalk.gray('═'.repeat(50)));
      }
    }
    
    console.log();
  });