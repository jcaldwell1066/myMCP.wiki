>> now the same process for TASK-09-REFINEMENT.md as-if mode

> [!CAUTION]
> This document is incomplete, and sections we have are out of order.  
> 1, 2, 4, 5, 7, and 3.1 are below but is this anything worthwhile or toxic slop?

# TASK-09: Council of Three Realms Quest Implementation Guide

## Overview

This guide documents the complete implementation of the "Council of Three Realms" quest, which combines real-world timezone coordination with fantasy narrative. The system includes timezone conversion mechanics, team discovery with fantasy character generation, meeting scheduling with voting logic, and calendar integration for practical team coordination.

## Architecture Overview

```
Fantasy Quest Layer → Real-World Functionality → Practical Outcomes
        ↓                      ↓                       ↓
Council Members → Team Discovery → Fantasy Characters
Time Realms → Timezone Conversion → Scheduling Logic  
Voting Ritual → Democratic Process → Meeting Consensus
Sacred Calendar → .ics Generation → Calendar Integration
```

### Component Integration
```
myMCP Engine ──┬─→ TimeRealmsService ──→ Timezone Conversion & DST
               │         ↓                     ↓
               ├─→ CouncilMembersService ──→ Team Discovery & Characters
               │         ↓                     ↓
               ├─→ CouncilMeetingsService ──→ Scheduling & Voting Logic
               │         ↓                     ↓
               └─→ CalendarService ──→ .ics Generation & Integration
                         ↓                     ↓
               CLI Quest Commands ──→ Fantasy-themed Interfaces
```

---

## Phase 1: Core Services Architecture

### 1.1 Enhanced Dependencies

**Updated `packages/engine/package.json`:**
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
    "validator": "^13.11.0",
    "luxon": "^3.4.0",
    "ics": "^3.7.0",
    "node-cron": "^3.0.3",
    "sqlite3": "^5.1.6",
    "email-validator": "^2.0.4"
  }
}
```

### 1.2 Type Definitions

**Enhanced shared types (`shared/types/src/index.ts`):**
```typescript
// Council Quest Types
export interface CouncilMember {
  id: string;
  realName: string;
  email: string;
  timezone: string;
  fantasyCharacter: FantasyCharacter;
  joinedAt: Date;
  questProgress: QuestProgress;
  preferences: MemberPreferences;
}

export interface FantasyCharacter {
  name: string;
  title: string;
  realm: 'Eastern Realm' | 'Western Realm' | 'Northern Realm';
  specialization: string;
  backstory: string;
  avatar: string; // ASCII art representation
  traits: string[];
  quote: string;
}

export interface QuestProgress {
  stepCompleted: Record<string, boolean>;
  meetingsAttended: number;
  votingParticipation: number;
  leadershipActions: number;
  collaborationScore: number;
}

export interface MemberPreferences {
  preferredMeetingTimes: TimeSlot[];
  availableDays: DayOfWeek[];
  timezoneFriendly: boolean;
  notificationMethods: NotificationMethod[];
  meetingDuration: number; // minutes
}

export interface TimeSlot {
  startHour: number; // 24-hour format
  endHour: number;
  timezone: string;
}

export type DayOfWeek = 'monday' | 'tuesday' | 'wednesday' | 'thursday' | 'friday' | 'saturday' | 'sunday';
export type NotificationMethod = 'email' | 'discord' | 'slack' | 'webhook';

export interface CouncilMeeting {
  id: string;
  title: string;
  description: string;
  proposedBy: string; // member ID
  schedulingPhase: 'proposal' | 'voting' | 'scheduled' | 'completed' | 'cancelled';
  timeSlotOptions: MeetingTimeOption[];
  votes: MeetingVote[];
  finalTimeSlot?: MeetingTimeOption;
  participants: string[]; // member IDs
  agenda: AgendaItem[];
  questRewards: QuestReward[];
  createdAt: Date;
  updatedAt: Date;
  scheduledFor?: Date;
}

export interface MeetingTimeOption {
  id: string;
  startTime: Date;
  duration: number; // minutes
  timezone: string;
  description: string;
  score: number; // calculated preference score
  conflicts: TimeConflict[];
}

export interface MeetingVote {
  memberId: string;
  timeSlotId: string;
  preference: 'ideal' | 'acceptable' | 'difficult' | 'impossible';
  comment?: string;
  votedAt: Date;
}

export interface TimeConflict {
  memberId: string;
  conflictType: 'work_hours' | 'personal' | 'timezone_difficulty' | 'other';
  severity: 'minor' | 'major' | 'blocking';
  description: string;
}

export interface AgendaItem {
  id: string;
  title: string;
  description: string;
  estimatedDuration: number; // minutes
  owner: string; // member ID
  priority: 'high' | 'medium' | 'low';
  questObjective?: string;
}

export interface QuestReward {
  type: 'experience' | 'artifact' | 'skill_unlock' | 'title';
  name: string;
  description: string;
  value: number;
  recipients: string[]; // member IDs, empty = all participants
}

export interface TimezoneInfo {
  identifier: string; // e.g., 'America/New_York'
  displayName: string;
  abbreviation: string;
  offset: number; // minutes from UTC
  isDST: boolean;
  realm: 'Eastern Realm' | 'Western Realm' | 'Northern Realm';
  realmDescription: string;
}

export interface CouncilSession {
  id: string;
  questInstanceId: string;
  members: CouncilMember[];
  meetings: CouncilMeeting[];
  currentPhase: 'recruitment' | 'scheduling' | 'active' | 'completed';
  questMaster: string; // member ID of quest initiator
  createdAt: Date;
  completedAt?: Date;
  achievements: SessionAchievement[];
}

export interface SessionAchievement {
  id: string;
  type: 'first_council' | 'timezone_master' | 'meeting_organizer' | 'collaboration_champion';
  name: string;
  description: string;
  unlockedBy: string; // member ID
  unlockedAt: Date;
  questPoints: number;
}

export interface CalendarExport {
  format: 'ics' | 'google' | 'outlook' | 'json';
  content: string;
  filename: string;
  metadata: {
    generatedAt: Date;
    meetingId: string;
    participants: number;
    timezone: string;
  };
}
```

---

## Phase 2: TimeRealmsService Implementation

### 2.1 Core TimeRealmsService Class

**`packages/engine/src/services/TimeRealmsService.ts`:**
```typescript
import { DateTime, IANAZone } from 'luxon';
import { TimezoneInfo, TimeSlot, MeetingTimeOption, TimeConflict } from '@mymcp/types';

export class TimeRealmsService {
  private realmMappings: Map<string, string> = new Map();
  private timezoneCache: Map<string, TimezoneInfo> = new Map();
  
  constructor() {
    this.initializeRealmMappings();
  }
  
  private initializeRealmMappings() {
    // Map timezone regions to fantasy realms
    const easternRealm = [
      'America/New_York', 'America/Toronto', 'America/Detroit', 'America/Montreal',
      'America/Boston', 'America/Atlanta', 'America/Miami', 'America/Indianapolis'
    ];
    
    const westernRealm = [
      'America/Los_Angeles', 'America/San_Francisco', 'America/Vancouver', 
      'America/Seattle', 'America/Las_Vegas', 'America/Phoenix', 'America/Denver'
    ];
    
    const northernRealm = [
      'Europe/London', 'Europe/Paris', 'Europe/Berlin', 'Europe/Madrid',
      'Europe/Rome', 'Europe/Amsterdam', 'Asia/Tokyo', 'Asia/Singapore',
      'Australia/Sydney', 'Asia/Shanghai'
    ];
    
    easternRealm.forEach(tz => this.realmMappings.set(tz, 'Eastern Realm'));
    westernRealm.forEach(tz => this.realmMappings.set(tz, 'Western Realm'));
    northernRealm.forEach(tz => this.realmMappings.set(tz, 'Northern Realm'));
  }
  
  // Core timezone operations
  getTimezoneInfo(timezone: string): TimezoneInfo | null {
    // Check cache first
    if (this.timezoneCache.has(timezone)) {
      return this.timezoneCache.get(timezone)!;
    }
    
    try {
      const zone = IANAZone.create(timezone);
      if (!zone.isValid) {
        console.warn(`Invalid timezone: ${timezone}`);
        return null;
      }
      
      const now = DateTime.now().setZone(timezone);
      const realm = this.realmMappings.get(timezone) || this.inferRealmFromTimezone(timezone);
      
      const timezoneInfo: TimezoneInfo = {
        identifier: timezone,
        displayName: this.getDisplayName(timezone),
        abbreviation: now.toFormat('ZZZZ'),
        offset: now.offset,
        isDST: now.isInDST,
        realm: realm as any,
        realmDescription: this.getRealmDescription(realm)
      };
      
      this.timezoneCache.set(timezone, timezoneInfo);
      return timezoneInfo;
    } catch (error) {
      console.error(`Error getting timezone info for ${timezone}:`, error);
      return null;
    }
  }
  
  private getDisplayName(timezone: string): string {
    const parts = timezone.split('/');
    const city = parts[parts.length - 1].replace(/_/g, ' ');
    const region = parts[0];
    
    return `${city} (${region})`;
  }
  
  private inferRealmFromTimezone(timezone: string): string {
    const offset = DateTime.now().setZone(timezone).offset;
    
    // Rough mapping based on UTC offset
    if (offset >= -300 && offset <= -240) return 'Eastern Realm'; // UTC-5 to UTC-4
    if (offset >= -480 && offset <= -420) return 'Western Realm'; // UTC-8 to UTC-7
    return 'Northern Realm'; // Everything else
  }
  
  private getRealmDescription(realm: string): string {
    const descriptions = {
      'Eastern Realm': 'The mystical lands where the sun first greets the council',
      'Western Realm': 'The twilight territories where day finds its rest',
      'Northern Realm': 'The ancient domains across the great waters'
    };
    
    return descriptions[realm as keyof typeof descriptions] || 'Unknown realm';
  }
  
  // Meeting time optimization
  findOptimalMeetingTimes(
    memberTimezones: string[],
    preferredSlots: TimeSlot[],
    duration: number = 60,
    daysAhead: number = 14
  ): MeetingTimeOption[] {
    const options: MeetingTimeOption[] = [];
    const startDate = DateTime.now();
    
    for (let day = 1; day <= daysAhead; day++) {
      const targetDate = startDate.plus({ days: day });
      
      // Try different start times throughout the day
      for (let hour = 8; hour <= 20; hour += 2) {
        const baseTime = targetDate.set({ hour, minute: 0, second: 0 });
        
        // Evaluate this time slot for all member timezones
        const score = this.evaluateTimeSlot(baseTime, memberTimezones, preferredSlots);
        const conflicts = this.findTimeConflicts(baseTime, memberTimezones, duration);
        
        if (score > 0) { // Only include viable options
          options.push({
            id: `${baseTime.toISO()}-${duration}`,
            startTime: baseTime.toJSDate(),
            duration,
            timezone: 'UTC',
            description: this.generateTimeDescription(baseTime, memberTimezones),
            score,
            conflicts
          });
        }
      }
    }
    
    // Sort by score (higher is better) and return top options
    return options
      .sort((a, b) => b.score - a.score)
      .slice(0, 10);
  }
  
  private evaluateTimeSlot(
    baseTime: DateTime,
    memberTimezones: string[],
    preferredSlots: TimeSlot[]
  ): number {
    let totalScore = 0;
    
    for (const timezone of memberTimezones) {
      const localTime = baseTime.setZone(timezone);
      const hour = localTime.hour;
      
      // Base score based on reasonable meeting hours (9 AM - 6 PM local)
      let memberScore = 0;
      if (hour >= 9 && hour <= 18) {
        memberScore = 100; // Perfect business hours
      } else if (hour >= 8 && hour <= 19) {
        memberScore = 75; // Acceptable extended hours
      } else if (hour >= 7 && hour <= 21) {
        memberScore = 50; // Early/late but manageable
      } else {
        memberScore = 0; // Unreasonable hours
      }
      
      // Bonus for preferred slots
      const preferredBonus = this.calculatePreferredSlotBonus(localTime, preferredSlots, timezone);
      memberScore += preferredBonus;
      
      // Penalty for weekends (optional, configurable)
      if (localTime.weekday >= 6) {
        memberScore *= 0.7;
      }
      
      totalScore += memberScore;
    }
    
    return Math.round(totalScore / memberTimezones.length);
  }
  
  private calculatePreferredSlotBonus(
    localTime: DateTime,
    preferredSlots: TimeSlot[],
    timezone: string
  ): number {
    const relevantSlots = preferredSlots.filter(slot => 
      slot.timezone === timezone || slot.timezone === 'any'
    );
    
    if (relevantSlots.length === 0) return 0;
    
    const hour = localTime.hour;
    
    for (const slot of relevantSlots) {
      if (hour >= slot.startHour && hour <= slot.endHour) {
        return 25; // Bonus for preferred time
      }
    }
    
    return 0;
  }
  
  private findTimeConflicts(
    baseTime: DateTime,
    memberTimezones: string[],
    duration: number
  ): TimeConflict[] {
    const conflicts: TimeConflict[] = [];
    
    for (const timezone of memberTimezones) {
      const localTime = baseTime.setZone(timezone);
      const endTime = localTime.plus({ minutes: duration });
      
      // Check for various conflict types
      if (localTime.hour < 6 || localTime.hour > 22) {
        conflicts.push({
          memberId: timezone, // Using timezone as identifier for now
          conflictType: 'work_hours',
          severity: 'major',
          description: `Meeting time is ${localTime.toFormat('HH:mm')} local time`
        });
      }
      
      if (localTime.weekday === 6 || localTime.weekday === 7) {
        conflicts.push({
          memberId: timezone,
          conflictType: 'personal',
          severity: 'minor',
          description: 'Meeting falls on weekend'
        });
      }
      
      // Check for timezone difficulty (very early or very late)
      if (localTime.hour < 7 || localTime.hour > 21) {
        conflicts.push({
          memberId: timezone,
          conflictType: 'timezone_difficulty',
          severity: localTime.hour < 6 || localTime.hour > 22 ? 'major' : 'minor',
          description: `Challenging timezone: ${localTime.toFormat('HH:mm ZZZZ')}`
        });
      }
    }
    
    return conflicts;
  }
  
  private generateTimeDescription(baseTime: DateTime, memberTimezones: string[]): string {
    const descriptions: string[] = [];
    
    for (const timezone of memberTimezones) {
      const localTime = baseTime.setZone(timezone);
      const timezoneInfo = this.getTimezoneInfo(timezone);
      
      if (timezoneInfo) {
        descriptions.push(
          `${timezoneInfo.realm}: ${localTime.toFormat('HH:mm MMM dd')}`
        );
      }
    }
    
    return descriptions.join(' | ');
  }
  
  // Utility methods
  convertTimeToTimezone(time: Date, fromTimezone: string, toTimezone: string): Date {
    const dt = DateTime.fromJSDate(time, { zone: fromTimezone });
    return dt.setZone(toTimezone).toJSDate();
  }
  
  getTimeInAllRealms(baseTime: Date, memberTimezones: string[]): Record<string, string> {
    const result: Record<string, string> = {};
    const dt = DateTime.fromJSDate(baseTime);
    
    for (const timezone of memberTimezones) {
      const localTime = dt.setZone(timezone);
      const timezoneInfo = this.getTimezoneInfo(timezone);
      
      if (timezoneInfo) {
        result[timezoneInfo.realm] = localTime.toFormat('HH:mm ZZZZ (MMM dd)');
      }
    }
    
    return result;
  }
  
  calculateTimeDifference(time1: Date, timezone1: string, time2: Date, timezone2: string): number {
    const dt1 = DateTime.fromJSDate(time1, { zone: timezone1 });
    const dt2 = DateTime.fromJSDate(time2, { zone: timezone2 });
    
    return dt2.diff(dt1, 'hours').hours;
  }
  
  isDaylightSavingTransition(date: Date, timezone: string): boolean {
    const dt = DateTime.fromJSDate(date, { zone: timezone });
    const dayBefore = dt.minus({ days: 1 });
    
    return dt.isInDST !== dayBefore.isInDST;
  }
  
  getBusinessHoursOverlap(timezones: string[]): { startHour: number; endHour: number } | null {
    if (timezones.length === 0) return null;
    
    const businessHours = { start: 9, end: 17 }; // 9 AM - 5 PM
    let latestStart = -Infinity;
    let earliestEnd = Infinity;
    
    // Find the overlap of business hours across all timezones
    for (const timezone of timezones) {
      const now = DateTime.now();
      const localStart = now.set({ hour: businessHours.start, minute: 0 });
      const localEnd = now.set({ hour: businessHours.end, minute: 0 });
      
      // Convert to first timezone as reference
      const refStart = localStart.setZone(timezone).setZone(timezones[0]);
      const refEnd = localEnd.setZone(timezone).setZone(timezones[0]);
      
      latestStart = Math.max(latestStart, refStart.hour);
      earliestEnd = Math.min(earliestEnd, refEnd.hour);
    }
    
    if (latestStart >= earliestEnd) {
      return null; // No overlap
    }
    
    return {
      startHour: Math.ceil(latestStart),
      endHour: Math.floor(earliestEnd)
    };
  }
  
  clearCache(): void {
    this.timezoneCache.clear();
  }
}
```

---

## Phase 4: CouncilMeetingsService Implementation

### 4.1 Core CouncilMeetingsService Class

**`packages/engine/src/services/CouncilMeetingsService.ts`:**
```typescript
import { v4 as uuidv4 } from 'uuid';
import { DateTime } from 'luxon';
import {
  CouncilMeeting,
  MeetingTimeOption,
  MeetingVote,
  AgendaItem,
  QuestReward,
  CouncilMember,
  TimeConflict
} from '@mymcp/types';
import { TimeRealmsService } from './TimeRealmsService';
import { CouncilMembersService } from './CouncilMembersService';
import { ThemeService } from './ThemeService';

export class CouncilMeetingsService {
  private meetings: Map<string, CouncilMeeting> = new Map();
  private timeRealmsService: TimeRealmsService;
  private councilMembersService: CouncilMembersService;
  private themeService: ThemeService;
  private votingTimeoutHours: number = 48; // Default voting period
  
  constructor(
    timeRealmsService: TimeRealmsService,
    councilMembersService: CouncilMembersService,
    themeService: ThemeService
  ) {
    this.timeRealmsService = timeRealmsService;
    this.councilMembersService = councilMembersService;
    this.themeService = themeService;
  }
  
  // Meeting creation and management
  async proposeMeeting(
    proposerId: string,
    title: string,
    description: string,
    participants: string[],
    agenda?: AgendaItem[]
  ): Promise<CouncilMeeting | null> {
    const proposer = this.councilMembersService.getMember(proposerId);
    if (!proposer) {
      throw new Error('Proposer not found');
    }
    
    // Validate participants
    const validParticipants = participants.filter(id => 
      this.councilMembersService.getMember(id) !== null
    );
    
    if (validParticipants.length === 0) {
      throw new Error('No valid participants found');
    }
    
    // Get participant timezones for scheduling
    const participantTimezones = validParticipants
      .map(id => this.councilMembersService.getMember(id))
      .filter(member => member !== null)
      .map(member => member!.timezone);
    
    // Generate optimal meeting time options
    const timeOptions = this.timeRealmsService.findOptimalMeetingTimes(
      participantTimezones,
      this.getPreferredSlots(validParticipants),
      60, // Default 1 hour duration
      14  // Look 2 weeks ahead
    );
    
    // Create meeting
    const meeting: CouncilMeeting = {
      id: uuidv4(),
      title,
      description,
      proposedBy: proposerId,
      schedulingPhase: 'proposal',
      timeSlotOptions: timeOptions,
      votes: [],
      participants: validParticipants,
      agenda: agenda || this.generateDefaultAgenda(title),
      questRewards: this.generateQuestRewards(title, validParticipants.length),
      createdAt: new Date(),
      updatedAt: new Date()
    };
    
    this.meetings.set(meeting.id, meeting);
    
    // Update proposer's quest progress
    this.councilMembersService.updateQuestProgress(proposerId, 'propose-meeting', true);
    
    console.log(`📅 Meeting proposed: "${title}" by ${proposer.fantasyCharacter.name}`);
    
    // Start voting phase automatically
    await this.startVotingPhase(meeting.id);
    
    return meeting;
  }
  
  private getPreferredSlots(participantIds: string[]) {
    const slots = [];
    
    for (const participantId of participantIds) {
      const member = this.councilMembersService.getMember(participantId);
      if (member) {
        slots.push(...member.preferences.preferredMeetingTimes);
      }
    }
    
    return slots;
  }
  
  private generateDefaultAgenda(title: string): AgendaItem[] {
    return [
      {
        id: uuidv4(),
        title: 'Council Opening Ceremony',
        description: 'Traditional realm greetings and member introductions',
        estimatedDuration: 10,
        owner: 'system',
        priority: 'high'
      },
      {
        id: uuidv4(),
        title: title,
        description: 'Main discussion topic for this council session',
        estimatedDuration: 40,
        owner: 'system',
        priority: 'high',
        questObjective: 'Complete primary meeting objective'
      },
      {
        id: uuidv4(),
        title: 'Cross-Realm Coordination',
        description: 'Planning future collaborations across the three realms',
        estimatedDuration: 10,
        owner: 'system',
        priority: 'medium'
      }
    ];
  }
  
  private generateQuestRewards(title: string, participantCount: number): QuestReward[] {
    const baseRewards: QuestReward[] = [
      {
        type: 'experience',
        name: 'Council Participation',
        description: 'Experience gained from participating in cross-realm coordination',
        value: 50,
        recipients: [] // All participants
      }
    ];
    
    // Bonus rewards for larger meetings
    if (participantCount >= 3) {
      baseRewards.push({
        type: 'artifact',
        name: 'Harmony Crystal',
        description: 'A mystical crystal that resonates with successful collaboration',
        value: 25,
        recipients: []
      });
    }
    
    if (participantCount >= 5) {
      baseRewards.push({
        type: 'title',
        name: 'Master Coordinator',
        description: 'Recognized leader in multi-realm coordination',
        value: 100,
        recipients: []
      });
    }
    
    return baseRewards;
  }
  
  // Voting system
  async startVotingPhase(meetingId: string): Promise<boolean> {
    const meeting = this.meetings.get(meetingId);
    if (!meeting || meeting.schedulingPhase !== 'proposal') {
      return false;
    }
    
    meeting.schedulingPhase = 'voting';
    meeting.updatedAt = new Date();
    
    // Generate narrative about voting phase
    const votingNarrative = await this.generateVotingNarrative(meeting);
    
    console.log(`🗳️  Voting phase started for: ${meeting.title}`);
    console.log(votingNarrative);
    
    // Schedule automatic voting timeout
    this.scheduleVotingTimeout(meetingId);
    
    return true;
  }
  
  private async generateVotingNarrative(meeting: CouncilMeeting): Promise<string> {
    try {
      const narrativeRequest = {
        type: 'quest' as const,
        input: `The Council of Three Realms is voting on meeting times for "${meeting.title}"`,
        context: {
          player: { name: 'Council', level: 'master' },
          currentLocation: 'council chamber',
          timeOfDay: 'afternoon' as const,
          weatherMood: 'mysterious' as const,
          activeQuest: {
            title: meeting.title,
            description: meeting.description
          }
        } as any
      };
      
      const response = await this.themeService.generateThemedNarrative(narrativeRequest);
      return response.text;
    } catch (error) {
      return `The mystical voting crystals have been activated! Council members across the three realms must now cast their votes for the optimal meeting time for "${meeting.title}".`;
    }
  }
  
  async castVote(
    meetingId: string,
    memberId: string,
    timeSlotId: string,
    preference: 'ideal' | 'acceptable' | 'difficult' | 'impossible',
    comment?: string
  ): Promise<boolean> {
    const meeting = this.meetings.get(meetingId);
    if (!meeting || meeting.schedulingPhase !== 'voting') {
      return false;
    }
    
    const member = this.councilMembersService.getMember(memberId);
    if (!member || !meeting.participants.includes(memberId)) {
      return false;
    }
    
    // Check if time slot exists
    const timeSlot = meeting.timeSlotOptions.find(slot => slot.id === timeSlotId);
    if (!timeSlot) {
      return false;
    }
    
    // Remove any existing vote from this member
    meeting.votes = meeting.votes.filter(vote => vote.memberId !== memberId);
    
    // Add new vote
    const vote: MeetingVote = {
      memberId,
      timeSlotId,
      preference,
      comment,
      votedAt: new Date()
    };
    
    meeting.votes.push(vote);
    meeting.updatedAt = new Date();
    
    // Update member's quest progress
    this.councilMembersService.updateQuestProgress(memberId, 'vote-on-meeting', true);
    
    console.log(`🗳️  Vote cast by ${member.fantasyCharacter.name}: ${preference} for ${timeSlot.description}`);
    
    // Check if all participants have voted
    if (meeting.votes.length === meeting.participants.length) {
      await this.finalizeSchedule(meetingId);
    }
    
    return true;
  }
  
  private scheduleVotingTimeout(meetingId: string): void {
    setTimeout(async () => {
      const meeting = this.meetings.get(meetingId);
      if (meeting && meeting.schedulingPhase === 'voting') {
        console.log(`⏰ Voting timeout reached for: ${meeting.title}`);
        await this.finalizeSchedule(meetingId);
      }
    }, this.votingTimeoutHours * 60 * 60 * 1000);
  }
  
  async finalizeSchedule(meetingId: string): Promise<boolean> {
    const meeting = this.meetings.get(meetingId);
    if (!meeting || meeting.schedulingPhase !== 'voting') {
      return false;
    }
    
    // Calculate best time slot based on votes
    const bestTimeSlot = this.calculateOptimalTimeSlot(meeting);
    
    if (!bestTimeSlot) {
      meeting.schedulingPhase = 'cancelled';
      console.log(`❌ Meeting cancelled due to no viable time slot: ${meeting.title}`);
      return false;
    }
    
    meeting.finalTimeSlot = bestTimeSlot;
    meeting.scheduledFor = bestTimeSlot.startTime;
    meeting.schedulingPhase = 'scheduled';
    meeting.updatedAt = new Date();
    
    console.log(`✅ Meeting scheduled: ${meeting.title} at ${bestTimeSlot.description}`);
    
    // Generate celebratory narrative
    const scheduledNarrative = await this.generateScheduledNarrative(meeting);
    console.log(scheduledNarrative);
    
    return true;
  }
  
  private calculateOptimalTimeSlot(meeting: CouncilMeeting): MeetingTimeOption | null {
    if (meeting.votes.length === 0) {
      // No votes - use highest scored option
      return meeting.timeSlotOptions.length > 0 ? meeting.timeSlotOptions[0] : null;
    }
    
    // Score each time slot based on votes
    const timeSlotScores = new Map<string, number>();
    
    for (const timeSlot of meeting.timeSlotOptions) {
      let score = timeSlot.score; // Start with algorithmic score
      
      const votesForSlot = meeting.votes.filter(vote => vote.timeSlotId === timeSlot.id);
      
      for (const vote of votesForSlot) {
        switch (vote.preference) {
          case 'ideal':
            score += 100;
            break;
          case 'acceptable':
            score += 50;
            break;
          case 'difficult':
            score += 10;
            break;
          case 'impossible':
            score -= 1000; // Effectively eliminates this option
            break;
        }
      }
      
      // Penalty for missing votes (members who didn't vote)
      const missingVotes = meeting.participants.length - votesForSlot.length;
      score -= missingVotes * 25;
      
      timeSlotScores.set(timeSlot.id, score);
    }
    
    // Find highest scoring time slot
    let bestSlot = null;
    let bestScore = -Infinity;
    
    for (const [slotId, score] of timeSlotScores.entries()) {
      if (score > bestScore) {
        bestScore = score;
        bestSlot = meeting.timeSlotOptions.find(slot => slot.id === slotId) || null;
      }
    }
    
    return bestSlot;
  }
  
  private async generateScheduledNarrative(meeting: CouncilMeeting): Promise<string> {
    try {
      const narrativeRequest = {
        type: 'achievement' as const,
        input: `Meeting "${meeting.title}" has been successfully scheduled`,
        context: {
          player: { name: 'Council', level: 'master' },
          currentLocation: 'council chamber',
          timeOfDay: 'evening' as const,
          weatherMood: 'celebratory' as const
        } as any
      };
      
      const response = await this.themeService.generateThemedNarrative(narrativeRequest);
      return response.text;
    } catch (error) {
      return `🎉 The Three Realms celebrate! The council meeting "${meeting.title}" has been scheduled. The harmony crystals glow with the satisfaction of successful coordination across time and space.`;
    }
  }
  
  // Meeting management
  getMeeting(meetingId: string): CouncilMeeting | null {
    return this.meetings.get(meetingId) || null;
  }
  
  getAllMeetings(): CouncilMeeting[] {
    return Array.from(this.meetings.values());
  }
  
  getMeetingsForMember(memberId: string): CouncilMeeting[] {
    return Array.from(this.meetings.values())
      .filter(meeting => meeting.participants.includes(memberId));
  }
  
  getUpcomingMeetings(): CouncilMeeting[] {
    const now = new Date();
    return Array.from(this.meetings.values())
      .filter(meeting => 
        meeting.schedulingPhase === 'scheduled' && 
        meeting.scheduledFor && 
        meeting.scheduledFor > now
      )
      .sort((a, b) => 
        (a.scheduledFor?.getTime() || 0) - (b.scheduledFor?.getTime() || 0)
      );
  }
  
  async completeMeeting(meetingId: string, facilitatorId: string): Promise<boolean> {
    const meeting = this.meetings.get(meetingId);
    if (!meeting || meeting.schedulingPhase !== 'scheduled') {
      return false;
    }
    
    meeting.schedulingPhase = 'completed';
    meeting.updatedAt = new Date();
    
    // Award quest rewards to all participants
    await this.awardQuestRewards(meeting);
    
    // Update quest progress for participants
    for (const participantId of meeting.participants) {
      this.councilMembersService.updateQuestProgress(participantId, 'attend-meeting', true);
    }
    
    // Special recognition for facilitator
    this.councilMembersService.updateQuestProgress(facilitatorId, 'facilitate-discussion', true);
    
    console.log(`✅ Meeting completed: ${meeting.title}`);
    
    return true;
  }
  
  private async awardQuestRewards(meeting: CouncilMeeting): Promise<void> {
    for (const reward of meeting.questRewards) {
      const recipients = reward.recipients.length > 0 ? reward.recipients : meeting.participants;
      
      for (const memberId of recipients) {
        const member = this.councilMembersService.getMember(memberId);
        if (member) {
          // This would typically integrate with a proper rewards system
          console.log(`🏆 ${member.fantasyCharacter.name} receives: ${reward.name} (${reward.value} points)`);
        }
      }
    }
  }
  
  // Analytics and insights
  getMeetingAnalytics() {
    const meetings = this.getAllMeetings();
    const now = new Date();
    
    const analytics = {
      totalMeetings: meetings.length,
      completedMeetings: meetings.filter(m => m.schedulingPhase === 'completed').length,
      scheduledMeetings: meetings.filter(m => m.schedulingPhase === 'scheduled').length,
      cancelledMeetings: meetings.filter(m => m.schedulingPhase === 'cancelled').length,
      averageParticipants: 0,
      averageVotingTime: 0,
      mostActiveProposer: null as string | null,
      timeSlotPreferences: new Map<string, number>()
    };
    
    if (meetings.length > 0) {
      analytics.averageParticipants = meetings.reduce((sum, m) => sum + m.participants.length, 0) / meetings.length;
      
      // Calculate average voting time for completed meetings
      const completedMeetings = meetings.filter(m => m.schedulingPhase === 'completed');
      if (completedMeetings.length > 0) {
        const totalVotingTime = completedMeetings.reduce((sum, meeting) => {
          const votingStart = meeting.createdAt.getTime();
          const votingEnd = meeting.updatedAt.getTime();
          return sum + (votingEnd - votingStart);
        }, 0);
        
        analytics.averageVotingTime = totalVotingTime / completedMeetings.length / (1000 * 60 * 60); // Convert to hours
      }
      
      // Find most active proposer
      const proposerCounts = new Map<string, number>();
      meetings.forEach(meeting => {
        const count = proposerCounts.get(meeting.proposedBy) || 0;
        proposerCounts.set(meeting.proposedBy, count + 1);
      });
      
      let maxCount = 0;
      for (const [proposerId, count] of proposerCounts.entries()) {
        if (count > maxCount) {
          maxCount = count;
          analytics.mostActiveProposer = proposerId;
        }
      }
    }
    
    return analytics;
  }
  
  getTimezoneDistribution(): Record<string, number> {
    const distribution: Record<string, number> = {};
    const allMembers = this.councilMembersService.getAllMembers();
    
    allMembers.forEach(member => {
      const timezoneInfo = this.timeRealmsService.getTimezoneInfo(member.timezone);
      if (timezoneInfo) {
        const realm = timezoneInfo.realm;
        distribution[realm] = (distribution[realm] || 0) + 1;
      }
    });
    
    return distribution;
  }
  
  // Utility methods
  async rescheduleMeeting(
    meetingId: string,
    requesterId: string,
    reason: string
  ): Promise<boolean> {
    const meeting = this.meetings.get(meetingId);
    if (!meeting || !meeting.participants.includes(requesterId)) {
      return false;
    }
    
    // Reset to voting phase with new time options
    meeting.schedulingPhase = 'voting';
    meeting.votes = [];
    meeting.finalTimeSlot = undefined;
    meeting.scheduledFor = undefined;
    meeting.updatedAt = new Date();
    
    // Generate new time options
    const participantTimezones = meeting.participants
      .map(id => this.councilMembersService.getMember(id))
      .filter(member => member !== null)
      .map(member => member!.timezone);
    
    meeting.timeSlotOptions = this.timeRealmsService.findOptimalMeetingTimes(
      participantTimezones,
      this.getPreferredSlots(meeting.participants)
    );
    
    console.log(`🔄 Meeting rescheduled: ${meeting.title} - Reason: ${reason}`);
    
    return true;
  }
  
  extendVotingPeriod(meetingId: string, additionalHours: number): boolean {
    const meeting = this.meetings.get(meetingId);
    if (!meeting || meeting.schedulingPhase !== 'voting') {
      return false;
    }
    
    this.votingTimeoutHours += additionalHours;
    console.log(`⏰ Voting period extended by ${additionalHours} hours for: ${meeting.title}`);
    
    return true;
  }
}
```

---

## Phase 5: CalendarService Implementation

### 5.1 Core CalendarService Class

**`packages/engine/src/services/CalendarService.ts`:**
```typescript
import { createEvent, EventAttributes, createEvents } from 'ics';
import { DateTime } from 'luxon';
import { 
  CouncilMeeting, 
  CalendarExport, 
  CouncilMember,
  TimezoneInfo 
} from '@mymcp/types';
import { TimeRealmsService } from './TimeRealmsService';
import { CouncilMembersService } from './CouncilMembersService';

export class CalendarService {
  private timeRealmsService: TimeRealmsService;
  private councilMembersService: CouncilMembersService;
  
  constructor(
    timeRealmsService: TimeRealmsService,
    councilMembersService: CouncilMembersService
  ) {
    this.timeRealmsService = timeRealmsService;
    this.councilMembersService = councilMembersService;
  }
  
  // Calendar export generation
  async generateCalendarExport(
    meeting: CouncilMeeting,
    format: 'ics' | 'google' | 'outlook' | 'json' = 'ics'
  ): Promise<CalendarExport | null> {
    if (!meeting.finalTimeSlot || !meeting.scheduledFor) {
      throw new Error('Meeting must be scheduled before generating calendar export');
    }
    
    switch (format) {
      case 'ics':
        return this.generateICSExport(meeting);
      case 'google':
        return this.generateGoogleCalendarExport(meeting);
      case 'outlook':
        return this.generateOutlookExport(meeting);
      case 'json':
        return this.generateJSONExport(meeting);
      default:
        throw new Error(`Unsupported calendar format: ${format}`);
    }
  }
  
  private async generateICSExport(meeting: CouncilMeeting): Promise<CalendarExport> {
    const startTime = DateTime.fromJSDate(meeting.scheduledFor!);
    const endTime = startTime.plus({ minutes: meeting.finalTimeSlot!.duration });
    
    // Get participant details for attendee list
    const attendees = meeting.participants
      .map(id => this.councilMembersService.getMember(id))
      .filter(member => member !== null)
      .map(member => ({
        name: `${member!.fantasyCharacter.name} (${member!.realName})`,
        email: member!.email,
        rsvp: true,
        partstat: 'NEEDS-ACTION',
        role: 'REQ-PARTICIPANT'
      }));
    
    // Create agenda description with fantasy theming
    const agendaText = this.formatAgendaForCalendar(meeting);
    const timezoneInfo = this.formatTimezoneInfo(meeting);
    
    const event: EventAttributes = {
      start: [
        startTime.year,
        startTime.month,
        startTime.day,
        startTime.hour,
        startTime.minute
      ],
      end: [
        endTime.year,
        endTime.month,
        endTime.day,
        endTime.hour,
        endTime.minute
      ],
      title: `⚔️ ${meeting.title} - Council of Three Realms`,
      description: `
🏰 COUNCIL OF THREE REALMS MEETING 🏰

${meeting.description}

📅 REALM TIME COORDINATION:
${timezoneInfo}

📋 SACRED AGENDA:
${agendaText}

🎯 QUEST OBJECTIVES:
- Unite the realms through collaboration
- Master the ancient arts of timezone coordination
- Strengthen bonds across time and distance

⚜️ Council ID: ${meeting.id}
🎭 Proposed by: ${this.getProposerName(meeting.proposedBy)}

May the wisdom of the Three Realms guide our discussion!
      `.trim(),
      location: 'The Ethereal Council Chamber (Virtual Meeting)',
      url: this.generateMeetingURL(meeting),
      attendees,
      organizer: {
        name: 'Council of Three Realms',
        email: 'council@three-realms.quest'
      },
      categories: ['Council Meeting', 'Cross-Realm Coordination', 'Quest Activity'],
      status: 'CONFIRMED',
      productId: 'myMCP//Council of Three Realms//EN'
    };
    
    const { error, value } = createEvent(event);
    
    if (error) {
      throw new Error(`Failed to create ICS event: ${error}`);
    }
    
    return {
      format: 'ics',
      content: value!,
      filename: `council-meeting-${meeting.id}.ics`,
      metadata: {
        generatedAt: new Date(),
        meetingId: meeting.id,
        participants: meeting.participants.length,
        timezone: meeting.finalTimeSlot!.timezone
      }
    };
  }
  
  private formatAgendaForCalendar(meeting: CouncilMeeting): string {
    return meeting.agenda
      .map((item, index) => {
        const questIcon = item.questObjective ? '🎯' : '📝';
        return `${questIcon} ${item.title} (${item.estimatedDuration}min)
   ${item.description}`;
      })
      .join('\n\n');
  }
  
  private formatTimezoneInfo(meeting: CouncilMeeting): string {
    const timeInRealms = this.timeRealmsService.getTimeInAllRealms(
      meeting.scheduledFor!,
      meeting.participants.map(id => this.councilMembersService.getMember(id)?.timezone).filter(Boolean) as string[]
    );
    
    return Object.entries(timeInRealms)
      .map(([realm, time]) => `${realm}: ${time}`)
      .join('\n');
  }
  
  private getProposerName(proposerId: string): string {
    const proposer = this.councilMembersService.getMember(proposerId);
    return proposer ? 
      `${proposer.fantasyCharacter.name} (${proposer.realName})` : 
      'Unknown Council Member';
  }
  
  private generateMeetingURL(meeting: CouncilMeeting): string {
    // In a real implementation, this would generate actual meeting links
    return `https://council.three-realms.quest/meetings/${meeting.id}`;
  }
  
  private async generateGoogleCalendarExport(meeting: CouncilMeeting): Promise<CalendarExport> {
    const startTime = DateTime.fromJSDate(meeting.scheduledFor!);
    const endTime = startTime.plus({ minutes: meeting.finalTimeSlot!.duration });
    
    // Google Calendar URL format
    const googleParams = new URLSearchParams({
      action: 'TEMPLATE',
      text: `⚔️ ${meeting.title} - Council of Three Realms`,
      dates: `${startTime.toFormat('yyyyMMddTHHmmss')}Z/${endTime.toFormat('yyyyMMddTHHmmss')}Z`,
      details: `Council Meeting: ${meeting.description}\n\nMeeting ID: ${meeting.id}`,
      location: 'Virtual Council Chamber',
      sprop: 'name:Council of Three Realms'
    });
    
    const googleURL = `https://calendar.google.com/calendar/render?${googleParams.toString()}`;
    
    return {
      format: 'google',
      content: googleURL,
      filename: `google-calendar-link-${meeting.id}.txt`,
      metadata: {
        generatedAt: new Date(),
        meetingId: meeting.id,
        participants: meeting.participants.length,
        timezone: meeting.finalTimeSlot!.timezone
      }
    };
  }
  
  private async generateOutlookExport(meeting: CouncilMeeting): Promise<CalendarExport> {
    const startTime = DateTime.fromJSDate(meeting.scheduledFor!);
    const endTime = startTime.plus({ minutes: meeting.finalTimeSlot!.duration });
    
    // Outlook Web App URL format
    const outlookParams = new URLSearchParams({
      subject: `⚔️ ${meeting.title} - Council of Three Realms`,
      startdt: startTime.toISO()!,
      enddt: endTime.toISO()!,
      body: `Council Meeting: ${meeting.description}\n\nMeeting ID: ${meeting.id}`,
      location: 'Virtual Council Chamber'
    });
    
    const outlookURL = `https://outlook.live.com/calendar/0/deeplink/compose?${outlookParams.toString()}`;
    
    return {
      format: 'outlook',
      content: outlookURL,
      filename: `outlook-calendar-link-${meeting.id}.txt`,
      metadata: {
        generatedAt: new Date(),
        meetingId: meeting.id,
        participants: meeting.participants.length,
        timezone: meeting.finalTimeSlot!.timezone
      }
    };
  }
  
  private async generateJSONExport(meeting: CouncilMeeting): Promise<CalendarExport> {
    const calendarData = {
      event: {
        id: meeting.id,
        title: meeting.title,
        description: meeting.description,
        start: meeting.scheduledFor!.toISOString(),
        end: DateTime.fromJSDate(meeting.scheduledFor!)
          .plus({ minutes: meeting.finalTimeSlot!.duration })
          .toISO(),
        timezone: meeting.finalTimeSlot!.timezone,
        location: 'Virtual Council Chamber',
        organizer: this.getProposerName(meeting.proposedBy),
        attendees: meeting.participants.map(id => {
          const member = this.councilMembersService.getMember(id);
          return member ? {
            id: member.id,
            name: member.realName,
            email: member.email,
            character: member.fantasyCharacter.name,
            realm: member.fantasyCharacter.realm
          } : null;
        }).filter(Boolean),
        agenda: meeting.agenda,
        questRewards: meeting.questRewards,
        realmTimes: this.timeRealmsService.getTimeInAllRealms(
          meeting.scheduledFor!,
          meeting.participants.map(id => this.councilMembersService.getMember(id)?.timezone).filter(Boolean) as string[]
        )
      },
      metadata: {
        generatedAt: new Date().toISOString(),
        generator: 'myMCP Council of Three Realms',
        version: '1.0.0'
      }
    };
    
    return {
      format: 'json',
      content: JSON.stringify(calendarData, null, 2),
      filename: `council-meeting-${meeting.id}.json`,
      metadata: {
        generatedAt: new Date(),
        meetingId: meeting.id,
        participants: meeting.participants.length,
        timezone: meeting.finalTimeSlot!.timezone
      }
    };
  }
  
  // Bulk calendar operations
  async generateMultipleMeetingCalendar(
    meetings: CouncilMeeting[],
    format: 'ics' | 'json' = 'ics'
  ): Promise<CalendarExport | null> {
    const scheduledMeetings = meetings.filter(m => 
      m.schedulingPhase === 'scheduled' && m.finalTimeSlot && m.scheduledFor
    );
    
    if (scheduledMeetings.length === 0) {
      return null;
    }
    
    if (format === 'ics') {
      return this.generateBulkICSExport(scheduledMeetings);
    } else {
      return this.generateBulkJSONExport(scheduledMeetings);
    }
  }
  
  private async generateBulkICSExport(meetings: CouncilMeeting[]): Promise<CalendarExport> {
    const events: EventAttributes[] = [];
    
    for (const meeting of meetings) {
      const startTime = DateTime.fromJSDate(meeting.scheduledFor!);
      const endTime = startTime.plus({ minutes: meeting.finalTimeSlot!.duration });
      
      const attendees = meeting.participants
        .map(id => this.councilMembersService.getMember(id))
        .filter(member => member !== null)
        .map(member => ({
          name: `${member!.fantasyCharacter.name} (${member!.realName})`,
          email: member!.email
        }));
      
      events.push({
        start: [startTime.year, startTime.month, startTime.day, startTime.hour, startTime.minute],
        end: [endTime.year, endTime.month, endTime.day, endTime.hour, endTime.minute],
        title: `⚔️ ${meeting.title} - Council of Three Realms`,
        description: `${meeting.description}\n\nMeeting ID: ${meeting.id}`,
        location: 'Virtual Council Chamber',
        attendees,
        categories: ['Council Meeting', 'Cross-Realm Coordination']
      });
    }
    
    const { error, value } = createEvents(events);
    
    if (error) {
      throw new Error(`Failed to create bulk ICS calendar: ${error}`);
    }
    
    return {
      format: 'ics',
      content: value!,
      filename: `council-meetings-calendar.ics`,
      metadata: {
        generatedAt: new Date(),
        meetingId: 'bulk',
        participants: meetings.reduce((sum, m) => sum + m.participants.length, 0),
        timezone: 'UTC'
      }
    };
  }
  
  private async generateBulkJSONExport(meetings: CouncilMeeting[]): Promise<CalendarExport> {
    const calendarData = {
      calendar: {
        name: 'Council of Three Realms - Meeting Schedule',
        description: 'Scheduled meetings for cross-realm coordination and collaboration',
        timezone: 'UTC',
        events: meetings.map(meeting => ({
          id: meeting.id,
          title: meeting.title,
          description: meeting.description,
          start: meeting.scheduledFor!.toISOString(),
          end: DateTime.fromJSDate(meeting.scheduledFor!)
            .plus({ minutes: meeting.finalTimeSlot!.duration })
            .toISO(),
          participants: meeting.participants.length,
          realm_distribution: this.getRealmDistribution(meeting)
        }))
      },
      metadata: {
        generatedAt: new Date().toISOString(),
        totalMeetings: meetings.length,
        generator: 'myMCP Council of Three Realms'
      }
    };
    
    return {
      format: 'json',
      content: JSON.stringify(calendarData, null, 2),
      filename: 'council-meetings-calendar.json',
      metadata: {
        generatedAt: new Date(),
        meetingId: 'bulk',
        participants: meetings.reduce((sum, m) => sum + m.participants.length, 0),
        timezone: 'UTC'
      }
    };
  }
  
  private getRealmDistribution(meeting: CouncilMeeting): Record<string, number> {
    const distribution: Record<string, number> = {
      'Eastern Realm': 0,
      'Western Realm': 0,
      'Northern Realm': 0
    };
    
    meeting.participants.forEach(id => {
      const member = this.councilMembersService.getMember(id);
      if (member) {
        distribution[member.fantasyCharacter.realm]++;
      }
    });
    
    return distribution;
  }
  
  // Integration helpers
  generateMeetingReminder(
    meeting: CouncilMeeting,
    reminderTime: 'day_before' | 'hour_before' | 'fifteen_minutes'
  ): CalendarExport | null {
    if (!meeting.scheduledFor || !meeting.finalTimeSlot) {
      return null;
    }
    
    const meetingTime = DateTime.fromJSDate(meeting.scheduledFor);
    let reminderDateTime: DateTime;
    
    switch (reminderTime) {
      case 'day_before':
        reminderDateTime = meetingTime.minus({ days: 1 });
        break;
      case 'hour_before':
        reminderDateTime = meetingTime.minus({ hours: 1 });
        break;
      case 'fifteen_minutes':
        reminderDateTime = meetingTime.minus({ minutes: 15 });
        break;
    }
    
    const reminderEvent: EventAttributes = {
      start: [
        reminderDateTime.year,
        reminderDateTime.month,
        reminderDateTime.day,
        reminderDateTime.hour,
        reminderDateTime.minute
      ],
      duration: { minutes: 15 },
      title: `🔔 Council Meeting Reminder: ${meeting.title}`,
      description: `
⏰ COUNCIL MEETING REMINDER ⏰

Your presence is requested at the Council of Three Realms!

Meeting: ${meeting.title}
Scheduled: ${meetingTime.toFormat('cccc, MMMM dd, yyyy \'at\' HH:mm ZZZZ')}
Duration: ${meeting.finalTimeSlot.duration} minutes

Prepare yourself for cross-realm coordination and collaboration!

Meeting ID: ${meeting.id}
      `.trim(),
      categories: ['Reminder', 'Council Meeting'],
      alarms: [{
        action: 'display',
        trigger: { minutes: 0, before: true },
        description: `Council meeting "${meeting.title}" reminder`
      }]
    };
    
    const { error, value } = createEvent(reminderEvent);
    
    if (error) {
      console.error('Failed to create reminder event:', error);
      return null;
    }
    
    return {
      format: 'ics',
      content: value!,
      filename: `council-reminder-${meeting.id}-${reminderTime}.ics`,
      metadata: {
        generatedAt: new Date(),
        meetingId: meeting.id,
        participants: meeting.participants.length,
        timezone: meeting.finalTimeSlot.timezone
      }
    };
  }
  
  // Utility methods
  validateCalendarExport(calendarExport: CalendarExport): boolean {
    if (!calendarExport.content || !calendarExport.filename) {
      return false;
    }
    
    switch (calendarExport.format) {
      case 'ics':
        return calendarExport.content.includes('BEGIN:VCALENDAR') && 
               calendarExport.content.includes('END:VCALENDAR');
      case 'json':
        try {
          JSON.parse(calendarExport.content);
          return true;
        } catch {
          return false;
        }
      case 'google':
      case 'outlook':
        return calendarExport.content.startsWith('https://');
      default:
        return false;
    }
  }
  
  getCalendarStats(): {
    totalExports: number;
    formatDistribution: Record<string, number>;
    averageParticipants: number;
  } {
    // This would typically track actual usage statistics
    // For now, return placeholder data
    return {
      totalExports: 0,
      formatDistribution: { ics: 0, google: 0, outlook: 0, json: 0 },
      averageParticipants: 0
    };
  }
}
```

---

## Phase 7: CLI Quest Commands Implementation

### 7.1 Council Quest Command Group

**New CLI council commands in `packages/cli/src/index.ts`:**
```typescript
// Council Quest command group
const councilCmd = program
  .command('council')
  .description('Participate in the Council of Three Realms quest');

// Register as council member
councilCmd
  .command('register')
  .description('Join the Council of Three Realms')
  .option('-n, --name <name>', 'your real name')
  .option('-e, --email <email>', 'your email address')
  .option('-t, --timezone <timezone>', 'your timezone (e.g., America/New_York)')
  .option('-i, --interactive', 'interactive registration mode')
  .action(async (options) => {
    try {
      let registrationData: any = {};
      
      if (options.interactive || (!options.name || !options.email || !options.timezone)) {
        console.log(chalk.blue('🏰 Welcome to the Council of Three Realms Registration'));
        console.log(chalk.gray('═'.repeat(60)));
        console.log();
        
        // Interactive registration
        const questions = [
          {
            type: 'input',
            name: 'realName',
            message: 'What is your real name?',
            validate: (input: string) => input.trim().length >= 2 || 'Name must be at least 2 characters'
          },
          {
            type: 'input',
            name: 'email',
            message: 'What is your email address?',
            validate: (input: string) => {
              const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
              return emailRegex.test(input) || 'Please enter a valid email address';
            }
          },
          {
            type: 'list',
            name: 'timezone',
            message: 'Which realm time do you inhabit?',
            choices: [
              { name: '🌅 Eastern Realm (America/New_York)', value: 'America/New_York' },
              { name: '🌄 Eastern Realm (America/Toronto)', value: 'America/Toronto' },
              { name: '🌇 Western Realm (America/Los_Angeles)', value: 'America/Los_Angeles' },
              { name: '🌆 Western Realm (America/Vancouver)', value: 'America/Vancouver' },
              { name: '🏰 Northern Realm (Europe/London)', value: 'Europe/London' },
              { name: '🗼 Northern Realm (Europe/Paris)', value: 'Europe/Paris' },
              { name: '🌸 Northern Realm (Asia/Tokyo)', value: 'Asia/Tokyo' },
              { name: '🏮 Northern Realm (Asia/Shanghai)', value: 'Asia/Shanghai' },
              { name: '📝 Enter custom timezone', value: 'custom' }
            ]
          }
        ];
        
        const answers = await inquirer.prompt(questions);
        
        if (answers.timezone === 'custom') {
          const customTz = await inquirer.prompt([{
            type: 'input',
            name: 'customTimezone',
            message: 'Enter your timezone (e.g., America/Chicago):',
            validate: (input: string) => input.includes('/') || 'Please enter a valid timezone format'
          }]);
          answers.timezone = customTz.customTimezone;
        }
        
        registrationData = answers;
      } else {
        registrationData = {
          realName: options.name,
          email: options.email,
          timezone: options.timezone
        };
      }
      
      // Register with the API
      const apiClient = createApiClient();
      const response = await apiClient.post('/council/register', registrationData);
      const { member, welcomeMessage } = response.data.data;
      
      console.log(chalk.green('✅ Registration successful!'));
      console.log();
      
      // Display fantasy character information
      console.log(chalk.blue('🎭 Your Fantasy Character:'));
      console.log(chalk.gray('─'.repeat(50)));
      console.log(chalk.cyan(`Name: ${member.fantasyCharacter.name}`));
      console.log(chalk.yellow(`Title: ${member.fantasyCharacter.title}`));
      console.log(chalk.magenta(`Realm: ${member.fantasyCharacter.realm}`));
      console.log(chalk.green(`Specialization: ${member.fantasyCharacter.specialization}`));
      console.log(chalk.blue(`Traits: ${member.fantasyCharacter.traits.join(', ')}`));
      console.log();
      console.log(chalk.italic(`"${member.fantasyCharacter.quote}"`));
      console.log();
      
      // Display character avatar
      if (member.fantasyCharacter.avatar) {
        console.log(chalk.blue('👤 Character Avatar:'));
        console.log(member.fantasyCharacter.avatar);
        console.log();
      }
      
      // Display welcome narrative
      console.log(chalk.blue('📜 Welcome to the Council:'));
      console.log(chalk.gray('─'.repeat(50)));
      console.log(chalk.white(welcomeMessage));
      console.log(chalk.gray('─'.repeat(50)));
      console.log();
      
      // Show next steps
      console.log(chalk.yellow('🎯 Next Steps:'));
      console.log(chalk.gray('  mycli council members     - View all council members'));
      console.log(chalk.gray('  mycli council meetings propose - Propose a new meeting'));
      console.log(chalk.gray('  mycli council meetings list    - View upcoming meetings'));
      console.log();
      
    } catch (error) {
      if (error.response?.status === 400) {
        console.log(chalk.red(`❌ Registration failed: ${error.response.data.error}`));
      } else {
        handleApiError(error, 'Failed to register for council');
      }
    }
  });

// List council members
councilCmd
  .command('members')
  .description('View all members of the Council of Three Realms')
  .option('-r, --realm <realm>', 'filter by realm (eastern, western, northern)')
  .option('-s, --stats', 'show council statistics')
  .action(async (options) => {
    try {
      const apiClient = createApiClient();
      const response = await apiClient.get('/council/members');
      const { members, statistics } = response.data.data;
      
      if (options.stats) {
        console.log(chalk.blue('📊 Council Statistics'));
        console.log(chalk.gray('═'.repeat(40)));
        console.log(chalk.cyan(`Total Members: ${statistics.totalMembers}`));
        console.log(chalk.yellow(`Most Active Realm: ${statistics.mostActiveRealm}`));
        console.log(chalk.green(`Average Meetings Attended: ${statistics.averageMeetingsAttended.toFixed(1)}`));
        console.log(chalk.magenta(`Average Leadership Actions: ${statistics.averageLeadershipActions.toFixed(1)}`));
        console.log();
        
        console.log(chalk.blue('🏰 Realm Distribution:'));
        Object.entries(statistics.realmDistribution).forEach(([realm, count]) => {
          const realmIcon = realm === 'Eastern Realm' ? '🌅' : 
                          realm === 'Western Realm' ? '🌇' : '🏰';
          console.log(`  ${realmIcon} ${realm}: ${count} members`);
        });
        console.log();
      }
      
      // Filter members if realm specified
      let filteredMembers = members;
      if (options.realm) {
        const realmMap = {
          'eastern': 'Eastern Realm',
          'western': 'Western Realm', 
          'northern': 'Northern Realm'
        };
        const targetRealm = realmMap[options.realm.toLowerCase() as keyof typeof realmMap];
        if (targetRealm) {
          filteredMembers = members.filter((m: any) => m.fantasyCharacter.realm === targetRealm);
        }
      }
      
      if (filteredMembers.length === 0) {
        console.log(chalk.yellow('⚠️  No council members found'));
        return;
      }
      
      console.log(chalk.blue(`🏛️  Council Members${options.realm ? ` (${options.realm} realm)` : ''}`));
      console.log(chalk.gray('═'.repeat(60)));
      
      filteredMembers.forEach((member: any, index: number) => {
        const realmIcon = member.fantasyCharacter.realm === 'Eastern Realm' ? '🌅' : 
                         member.fantasyCharacter.realm === 'Western Realm' ? '🌇' : '🏰';
        
        console.log(`${realmIcon} ${chalk.cyan(member.fantasyCharacter.name)}`);
        console.log(`   ${chalk.gray('Title:')} ${member.fantasyCharacter.title}`);
        console.log(`   ${chalk.gray('Specialization:')} ${member.fantasyCharacter.specialization}`);
        console.log(`   ${chalk.gray('Real Name:')} ${member.realName}`);
        console.log(`   ${chalk.gray('Meetings Attended:')} ${member.questProgress.meetingsAttended}`);
        console.log(`   ${chalk.gray('Leadership Actions:')} ${member.questProgress.leadershipActions}`);
        
        if (index < filteredMembers.length - 1) {
          console.log();
        }
      });
      
      console.log();
      console.log(chalk.gray(`Total: ${filteredMembers.length} council members`));
      
    } catch (error) {
      handleApiError(error, 'Failed to get council members');
    }
  });

// Meeting management commands
const meetingsCmd = councilCmd
  .command('meetings')
  .description('Manage council meetings and coordination');

// Propose a new meeting
meetingsCmd
  .command('propose')
  .description('Propose a new council meeting')
  .option('-t, --title <title>', 'meeting title')
  .option('-d, --description <description>', 'meeting description')
  .option('-p, --participants <participants>', 'comma-separated list of participant emails')
  .option('-i, --interactive', 'interactive meeting proposal')
  .action(async (options) => {
    try {
      // First, get current user's member ID (this would normally be stored in config)
      const apiClient = createApiClient();
      const membersResponse = await apiClient.get('/council/members');
      const members = membersResponse.data.data.members;
      
      if (members.length === 0) {
        console.log(chalk.yellow('⚠️  No council members found. Register first with: mycli council register'));
        return;
      }
      
      let proposalData: any = {};
      
      if (options.interactive || (!options.title || !options.description)) {
        console.log(chalk.blue('🏛️  Propose New Council Meeting'));
        console.log(chalk.gray('═'.repeat(50)));
        console.log();
        
        // Select proposer
        const proposerQuestion = await inquirer.prompt([{
          type: 'list',
          name: 'proposerId',
          message: 'Who is proposing this meeting?',
          choices: members.map((m: any) => ({
            name: `${m.fantasyCharacter.name} (${m.realName})`,
            value: m.id
          }))
        }]);
        
        // Meeting details
        const meetingQuestions = [
          {
            type: 'input',
            name: 'title',
            message: 'What is the meeting title?',
            validate: (input: string) => input.trim().length >= 5 || 'Title must be at least 5 characters'
          },
          {
            type: 'input',
            name: 'description',
            message: 'Describe the meeting purpose:',
            validate: (input: string) => input.trim().length >= 10 || 'Description must be at least 10 characters'
          },
          {
            type: 'checkbox',
            name: 'participants',
            message: 'Select meeting participants:',
            choices: members
              .filter((m: any) => m.id !== proposerQuestion.proposerId)
              .map((m: any) => ({
                name: `${m.fantasyCharacter.name} (${m.fantasyCharacter.realm})`,
                value: m.id
              })),
            validate: (answer: any[]) => answer.length > 0 || 'Select at least one participant'
          }
        ];
        
        const meetingAnswers = await inquirer.prompt(meetingQuestions);
        
        proposalData = {
          proposerId: proposerQuestion.proposerId,
          title: meetingAnswers.title,
          description: meetingAnswers.description,
          participants: [proposerQuestion.proposerId, ...meetingAnswers.participants]
        };
      } else {
        // Non-interactive mode - need to resolve emails to member IDs
        const participantEmails = options.participants.split(',').map((e: string) => e.trim());
        const participantIds = members
          .filter((m: any) => participantEmails.includes(m.email))
          .map((m: any) => m.id);
        
        if (participantIds.length === 0) {
          console.log(chalk.red('❌ No valid participants found'));
          return;
        }
        
        proposalData = {
          proposerId: members[0].id, // Default to first member
          title: options.title,
          description: options.description,
          participants: participantIds
        };
      }
      
      // Submit proposal
      const response = await apiClient.post('/council/meetings/propose', proposalData);
      const meeting = response.data.data;
      
      console.log(chalk.green('✅ Meeting proposed successfully!'));
      console.log();
      
      console.log(chalk.blue('📅 Meeting Details:'));
      console.log(chalk.gray('─'.repeat(40)));
      console.log(chalk.cyan(`Title: ${meeting.title}`));
      console.log(chalk.yellow(`Description: ${meeting.description}`));
      console.log(chalk.magenta(`Participants: ${meeting.participants.length}`));
      console.log(chalk.green(`Phase: ${meeting.schedulingPhase}`));
      console.log(chalk.blue(`Meeting ID: ${meeting.id}`));
      console.log();
      
      console.log(chalk.blue('⏰ Proposed Time Options:'));
      meeting.timeSlotOptions.slice(0, 5).forEach((option: any, index: number) => {
        console.log(`  ${index + 1}. ${option.description} (Score: ${option.score})`);
      });
      console.log();
      
      console.log(chalk.yellow('🗳️  Voting Phase Active!'));
      console.log(chalk.gray('Council members can now vote on their preferred meeting times.'));
      console.log(chalk.gray(`Use: mycli council meetings vote ${meeting.id}`));
      console.log();
      
    } catch (error) {
      if (error.response?.status === 400) {
        console.log(chalk.red(`❌ Proposal failed: ${error.response.data.error}`));
      } else {
        handleApiError(error, 'Failed to propose meeting');
      }
    }
  });

// Vote on meeting times
meetingsCmd
  .command('vote')
  .description('Vote on proposed meeting times')
  .argument('<meetingId>', 'ID of the meeting to vote on')
  .option('-m, --member <memberId>', 'member ID (will prompt if not provided)')
  .action(async (meetingId, options) => {
    try {
      const apiClient = createApiClient();
      
      // Get meeting details
      const meetingResponse = await apiClient.get(`/council/meetings/${meetingId}`);
      const meeting = meetingResponse.data.data;
      
      if (meeting.schedulingPhase !== 'voting') {
        console.log(chalk.yellow(`⚠️  Meeting is not in voting phase (current: ${meeting.schedulingPhase})`));
        return;
      }
      
      // Get member selection
      let memberId = options.member;
      if (!memberId) {
        const membersResponse = await apiClient.get('/council/members');
        const members = membersResponse.data.data.members;
        const participantMembers = members.filter((m: any) => 
          meeting.participants.includes(m.id)
        );
        
        if (participantMembers.length === 0) {
          console.log(chalk.red('❌ No eligible voting members found'));
          return;
        }
        
        const memberSelection = await inquirer.prompt([{
          type: 'list',
          name: 'memberId',
          message: 'Which council member is voting?',
          choices: participantMembers.map((m: any) => ({
            name: `${m.fantasyCharacter.name} (${m.realName})`,
            value: m.id
          }))
        }]);
        
        memberId = memberSelection.memberId;
      }
      
      console.log(chalk.blue(`🗳️  Voting on: ${meeting.title}`));
      console.log(chalk.gray('═'.repeat(50)));
      console.log();
      
      // Display time options
      console.log(chalk.blue('⏰ Available Time Options:'));
      meeting.timeSlotOptions.forEach((option: any, index: number) => {
        console.log(`${chalk.yellow(`${index + 1}.`)} ${option.description}`);
        console.log(`   ${chalk.gray('Score:')} ${option.score}`);
        if (option.conflicts.length > 0) {
          console.log(`   ${chalk.red('⚠️  Conflicts:')} ${option.conflicts.length}`);
        }
        console.log();
      });
      
      // Get vote selection
      const voteQuestions = [
        {
          type: 'list',
          name: 'timeSlotId',
          message: 'Select your preferred time option:',
          choices: meeting.timeSlotOptions.map((option: any, index: number) => ({
            name: `${index + 1}. ${option.description}`,
            value: option.id
          }))
        },
        {
          type: 'list',
          name: 'preference',
          message: 'How would you rate this time for yourself?',
          choices: [
            { name: '⭐ Ideal - Perfect timing for me', value: 'ideal' },
            { name: '✅ Acceptable - I can make it work', value: 'acceptable' },
            { name: '⚠️  Difficult - Challenging but possible', value: 'difficult' },
            { name: '❌ Impossible - Cannot attend', value: 'impossible' }
          ]
        },
        {
          type: 'input',
          name: 'comment',
          message: 'Optional comment (press enter to skip):',
          default: ''
        }
      ];
      
      const voteAnswers = await inquirer.prompt(voteQuestions);
      
      // Submit vote
      const voteData = {
        memberId,
        timeSlotId: voteAnswers.timeSlotId,
        preference: voteAnswers.preference,
        comment: voteAnswers.comment || undefined
      };
      
      const voteResponse = await apiClient.post(`/council/meetings/${meetingId}/vote`, voteData);
      const updatedMeeting = voteResponse.data.data;
      
      console.log(chalk.green('✅ Vote cast successfully!'));
      console.log();
      
      console.log(chalk.blue('📊 Voting Progress:'));
      console.log(`${updatedMeeting.votes.length}/${updatedMeeting.participants.length} members have voted`);
      
      if (updatedMeeting.votes.length === updatedMeeting.participants.length) {
        console.log(chalk.green('🎉 All members have voted! Meeting will be scheduled automatically.'));
      }
      console.log();
      
    } catch (error) {
      if (error.response?.status === 404) {
        console.log(chalk.red('❌ Meeting not found'));
      } else if (error.response?.status === 400) {
        console.log(chalk.red(`❌ Voting failed: ${error.response.data.error}`));
      } else {
        handleApiError(error, 'Failed to cast vote');
      }
    }
  });

// List meetings
meetingsCmd
  .command('list')
  .description('List council meetings')
  .option('-s, --status <status>', 'filter by status (proposal, voting, scheduled, completed)')
  .option('-m, --member <memberId>', 'filter by member participation')
  .option('--upcoming', 'show only upcoming scheduled meetings')
  .action(async (options) => {
    try {
      const apiClient = createApiClient();
      
      const params: any = {};
      if (options.member) params.memberId = options.member;
      if (options.status) params.status = options.status;
      
      const response = await apiClient.get('/council/meetings', { params });
      let meetings = response.data.data.meetings;
      const analytics = response.data.data.analytics;
      
      if (options.upcoming) {
        const now = new Date();
        meetings = meetings.filter((m: any) => 
          m.schedulingPhase === 'scheduled' && 
          new Date(m.scheduledFor) > now
        );
      }
      
      if (meetings.length === 0) {
        console.log(chalk.yellow('⚠️  No meetings found'));
        return;
      }
      
      console.log(chalk.blue('📅 Council Meetings'));
      console.log(chalk.gray('═'.repeat(50)));
      console.log();
      
      meetings.forEach((meeting: any, index: number) => {
        const statusIcon = {
          'proposal': '📝',
          'voting': '🗳️ ',
          'scheduled': '✅',
          'completed': '🏆',
          'cancelled': '❌'
        }[meeting.schedulingPhase] || '❓';
        
        console.log(`${statusIcon} ${chalk.cyan(meeting.title)}`);
        console.log(`   ${chalk.gray('Status:')} ${meeting.schedulingPhase}`);
        console.log(`   ${chalk.gray('Participants:')} ${meeting.participants.length}`);
        
        if (meeting.scheduledFor) {
          const meetingDate = new Date(meeting.scheduledFor);
          console.log(`   ${chalk.gray('Scheduled:')} ${meetingDate.toLocaleString()}`);
        }
        
        if (meeting.schedulingPhase === 'voting') {
          console.log(`   ${chalk.gray('Votes:')} ${meeting.votes.length}/${meeting.participants.length}`);
        }
        
        console.log(`   ${chalk.gray('ID:')} ${meeting.id}`);
        
        if (index < meetings.length - 1) {
          console.log();
        }
      });
      
      console.log();
      console.log(chalk.blue('📊 Meeting Analytics:'));
      console.log(`Total: ${analytics.totalMeetings} | Completed: ${analytics.completedMeetings} | Scheduled: ${analytics.scheduledMeetings}`);
      
    } catch (error) {
      handleApiError(error, 'Failed to get meetings');
    }
  });

// Get calendar export
meetingsCmd
  .command('calendar')
  .description('Export meeting to calendar')
  .argument('<meetingId>', 'ID of the meeting to export')
  .option('-f, --format <format>', 'calendar format (ics, google, outlook, json)', 'ics')
  .option('-o, --output <filename>', 'save to file instead of displaying')
  .action(async (meetingId, options) => {
    try {
      const apiClient = createApiClient();
      
      const response = await apiClient.get(`/council/meetings/${meetingId}/calendar`, {
        params: { format: options.format },
        responseType: 'text'
      });
      
      if (options.output) {
        require('fs').writeFileSync(options.output, response.data);
        console.log(chalk.green(`✅ Calendar export saved to: ${options.output}`));
      } else {
        console.log(chalk.blue(`📅 Calendar Export (${options.format.toUpperCase()})`));
        console.log(chalk.gray('═'.repeat(50)));
        
        if (options.format === 'ics' || options.format === 'json') {
          console.log(response.data);
        } else {
          console.log(chalk.cyan('Calendar Link:'));
          console.log(response.data);
        }
      }
      
    } catch (error) {
      if (error.response?.status === 404) {
        console.log(chalk.red('❌ Meeting not found'));
      } else {
        handleApiError(error, 'Failed to export calendar');
      }
    }
  });

// Enhanced status command to show council quest progress
program
  .command('status')
  .description('Show current game status and quest progress')
  .option('--council', 'show detailed council quest progress')
  .action(async (options) => {
    // ... existing status code ...
    
    if (options.council || (state.quests.active && state.quests.active.id === 'global-meeting')) {
      try {
        const apiClient = createApiClient();
        
        // Try to get council information
        const membersResponse = await apiClient.get('/council/members');
        const meetingsResponse = await apiClient.get('/council/meetings');
        
        const members = membersResponse.data.data.members;
        const meetings = meetingsResponse.data.data.meetings;
        const analytics = meetingsResponse.data.data.analytics;
        
        console.log();
        console.log(chalk.blue('🏰 Council of Three Realms Progress'));
        console.log(chalk.gray('═'.repeat(50)));
        console.log(chalk.cyan(`Council Members: ${members.length}`));
        console.log(chalk.yellow(`Total Meetings: ${analytics.totalMeetings}`));
        console.log(chalk.green(`Completed Meetings: ${analytics.completedMeetings}`));
        console.log(chalk.magenta(`Active Proposals: ${meetings.filter((m: any) => m.schedulingPhase === 'voting').length}`));
        
        // Show user's council character if registered
        const userEmail = getConfig().email; // This would need to be stored in config
        if (userEmail) {
          const userMember = members.find((m: any) => m.email === userEmail);
          if (userMember) {
            console.log();
            console.log(chalk.blue('👤 Your Council Identity:'));
            console.log(`${chalk.cyan(userMember.fantasyCharacter.name)} - ${userMember.fantasyCharacter.title}`);
            console.log(`Realm: ${userMember.fantasyCharacter.realm}`);
            console.log(`Meetings Attended: ${userMember.questProgress.meetingsAttended}`);
          }
        }
        
      } catch (error) {
        // Council services not available or user not registered
        console.log();
        console.log(chalk.yellow('🏰 Council of Three Realms'));
        console.log(chalk.gray('To begin your council quest, register with: mycli council register'));
      }
    }
    
    console.log();
  });

### 6.1 Enhanced Engine with Council Quest Support

**Updated `packages/engine/src/index.ts` - Council Quest Integration:**
```typescript
import { TimeRealmsService } from './services/TimeRealmsService';
import { CouncilMembersService } from './services/CouncilMembersService';
import { CouncilMeetingsService } from './services/CouncilMeetingsService';
import { CalendarService } from './services/CalendarService';

// Initialize Council Quest Services
const timeRealmsService = new TimeRealmsService();
const councilMembersService = new CouncilMembersService(timeRealmsService, themeService);
const councilMeetingsService = new CouncilMeetingsService(
  timeRealmsService,
  councilMembersService,
  themeService
);
const calendarService = new CalendarService(timeRealmsService, councilMembersService);

// Council Quest API Endpoints

// Member registration and management
app.post('/api/council/register', async (req, res) => {
  try {
    const { realName, email, timezone, preferences } = req.body;
    
    // Validation
    const schema = Joi.object({
      realName: Joi.string().min(2).max(50).required(),
      email: Joi.string().email().required(),
      timezone: Joi.string().required(),
      preferences: Joi.object().optional()
    });
    
    const { error } = schema.validate(req.body);
    if (error) {
      return res.status(400).json({
        success: false,
        error: error.details[0].message,
        timestamp: new Date()
      });
    }
    
    const member = await councilMembersService.registerMember(
      realName,
      email,
      timezone,
      preferences
    );
    
    if (member) {
      // Generate welcome narrative
      const welcomeNarrative = await generateWelcomeNarrative(member);
      
      res.json({
        success: true,
        data: {
          member,
          welcomeMessage: welcomeNarrative
        },
        timestamp: new Date()
      });
    } else {
      res.status(400).json({
        success: false,
        error: 'Failed to register member',
        timestamp: new Date()
      });
    }
  } catch (error) {
    console.error('Member registration error:', error);
    res.status(500).json({
      success: false,
      error: error.message || 'Registration failed',
      timestamp: new Date()
    });
  }
});

async function generateWelcomeNarrative(member: any): Promise<string> {
  try {
    const narrativeRequest = {
      type: 'quest-start' as const,
      input: `Welcome ${member.fantasyCharacter.name} to the Council of Three Realms`,
      context: {
        player: member.fantasyCharacter,
        gameState: {} as any,
        recentHistory: [],
        currentLocation: member.fantasyCharacter.realm.toLowerCase().replace(' realm', ''),
        inventory: [],
        timeOfDay: 'morning' as const,
        weatherMood: 'welcoming' as const
      }
    };
    
    const response = await themeService.generateThemedNarrative(narrativeRequest);
    return response.text;
  } catch (error) {
    return `Welcome, ${member.fantasyCharacter.name} of the ${member.fantasyCharacter.realm}! The Council of Three Realms celebrates your arrival. Your expertise in ${member.fantasyCharacter.specialization} will be invaluable in our quest to unite the realms through the ancient arts of coordination and collaboration.`;
  }
}

// Get council members
app.get('/api/council/members', (req, res) => {
  try {
    const members = councilMembersService.getAllMembers();
    const statistics = councilMembersService.getCouncilStatistics();
    
    res.json({
      success: true,
      data: {
        members,
        statistics
      },
      timestamp: new Date()
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      error: 'Failed to get council members',
      timestamp: new Date()
    });
  }
});

// Get member by ID
app.get('/api/council/members/:memberId', (req, res) => {
  try {
    const { memberId } = req.params;
    const member = councilMembersService.getMember(memberId);
    
    if (member) {
      res.json({
        success: true,
        data: member,
        timestamp: new Date()
      });
    } else {
      res.status(404).json({
        success: false,
        error: 'Member not found',
        timestamp: new Date()
      });
    }
  } catch (error) {
    res.status(500).json({
      success: false,
      error: 'Failed to get member',
      timestamp: new Date()
    });
  }
});

// Update member preferences
app.put('/api/council/members/:memberId/preferences', (req, res) => {
  try {
    const { memberId } = req.params;
    const preferences = req.body;
    
    const success = councilMembersService.updateMemberPreferences(memberId, preferences);
    
    if (success) {
      const updatedMember = councilMembersService.getMember(memberId);
      res.json({
        success: true,
        data: updatedMember,
        timestamp: new Date()
      });
    } else {
      res.status(404).json({
        success: false,
        error: 'Member not found',
        timestamp: new Date()
      });
    }
  } catch (error) {
    res.status(500).json({
      success: false,
      error: 'Failed to update preferences',
      timestamp: new Date()
    });
  }
});

// Meeting proposal
app.post('/api/council/meetings/propose', async (req, res) => {
  try {
    const { proposerId, title, description, participants, agenda } = req.body;
    
    const schema = Joi.object({
      proposerId: Joi.string().required(),
      title: Joi.string().min(5).max(100).required(),
      description: Joi.string().min(10).max(500).required(),
      participants: Joi.array().items(Joi.string()).min(1).required(),
      agenda: Joi.array().items(Joi.object()).optional()
    });
    
    const { error } = schema.validate(req.body);
    if (error) {
      return res.status(400).json({
        success: false,
        error: error.details[0].message,
        timestamp: new Date()
      });
    }
    
    const meeting = await councilMeetingsService.proposeMeeting(
      proposerId,
      title,
      description,
      participants,
      agenda
    );
    
    res.json({
      success: true,
      data: meeting,
      timestamp: new Date()
    });
  } catch (error) {
    console.error('Meeting proposal error:', error);
    res.status(500).json({
      success: false,
      error: error.message || 'Failed to propose meeting',
      timestamp: new Date()
    });
  }
});

// Vote on meeting time
app.post('/api/council/meetings/:meetingId/vote', async (req, res) => {
  try {
    const { meetingId } = req.params;
    const { memberId, timeSlotId, preference, comment } = req.body;
    
    const success = await councilMeetingsService.castVote(
      meetingId,
      memberId,
      timeSlotId,
      preference,
      comment
    );
    
    if (success) {
      const meeting = councilMeetingsService.getMeeting(meetingId);
      res.json({
        success: true,
        data: meeting,
        timestamp: new Date()
      });
    } else {
      res.status(400).json({
        success: false,
        error: 'Failed to cast vote',
        timestamp: new Date()
      });
    }
  } catch (error) {
    res.status(500).json({
      success: false,
      error: 'Voting failed',
      timestamp: new Date()
    });
  }
});

// Get meetings
app.get('/api/council/meetings', (req, res) => {
  try {
    const { memberId, status } = req.query;
    
    let meetings;
    if (memberId) {
      meetings = councilMeetingsService.getMeetingsForMember(memberId as string);
    } else {
      meetings = councilMeetingsService.getAllMeetings();
    }
    
    if (status) {
      meetings = meetings.filter(m => m.schedulingPhase === status);
    }
    
    const analytics = councilMeetingsService.getMeetingAnalytics();
    
    res.json({
      success: true,
      data: {
        meetings,
        analytics
      },
      timestamp: new Date()
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      error: 'Failed to get meetings',
      timestamp: new Date()
    });
  }
});

// Get specific meeting
app.get('/api/council/meetings/:meetingId', (req, res) => {
  try {
    const { meetingId } = req.params;
    const meeting = councilMeetingsService.getMeeting(meetingId);
    
    if (meeting) {
      res.json({
        success: true,
        data: meeting,
        timestamp: new Date()
      });
    } else {
      res.status(404).json({
        success: false,
        error: 'Meeting not found',
        timestamp: new Date()
      });
    }
  } catch (error) {
    res.status(500).json({
      success: false,
      error: 'Failed to get meeting',
      timestamp: new Date()
    });
  }
});

// Complete meeting
app.post('/api/council/meetings/:meetingId/complete', async (req, res) => {
  try {
    const { meetingId } = req.params;
    const { facilitatorId } = req.body;
    
    const success = await councilMeetingsService.completeMeeting(meetingId, facilitatorId);
    
    if (success) {
      const meeting = councilMeetingsService.getMeeting(meetingId);
      res.json({
        success: true,
        data: meeting,
        timestamp: new Date()
      });
    } else {
      res.status(400).json({
        success: false,
        error: 'Failed to complete meeting',
        timestamp: new Date()
      });
    }
  } catch (error) {
    res.status(500).json({
      success: false,
      error: 'Meeting completion failed',
      timestamp: new Date()
    });
  }
});

// Calendar export
app.get('/api/council/meetings/:meetingId/calendar', async (req, res) => {
  try {
    const { meetingId } = req.params;
    const { format = 'ics' } = req.query;
    
    const meeting = councilMeetingsService.getMeeting(meetingId);
    if (!meeting) {
      return res.status(404).json({
        success: false,
        error: 'Meeting not found',
        timestamp: new Date()
      });
    }
    
    const calendarExport = await calendarService.generateCalendarExport(
      meeting,
      format as any
    );
    
    if (calendarExport) {
      // Set appropriate content type based on format
      let contentType = 'text/plain';
      if (format === 'ics') {
        contentType = 'text/calendar';
      } else if (format === 'json') {
        contentType = 'application/json';
      }
      
      res.setHeader('Content-Type', contentType);
      res.setHeader('Content-Disposition', `attachment; filename="${calendarExport.filename}"`);
      res.send(calendarExport.content);
    } else {
      res.status(400).json({
        success: false,
        error: 'Failed to generate calendar export',
        timestamp: new Date()
      });
    }
  } catch (error) {
    console.error('Calendar export error:', error);
    res.status(500).json({
      success: false,
      error: error.message || 'Calendar export failed',
      timestamp: new Date()
    });
  }
});

// Timezone utilities
app.get('/api/council/timezones', (req, res) => {
  try {
    const { search } = req.query;
    
    // Get common timezones with realm mappings
    const commonTimezones = [
      'America/New_York', 'America/Los_Angeles', 'America/Chicago', 'America/Denver',
      'Europe/London', 'Europe/Paris', 'Europe/Berlin', 'Europe/Madrid',
      'Asia/Tokyo', 'Asia/Shanghai', 'Asia/Kolkata', 'Australia/Sydney',
      'America/Toronto', 'America/Vancouver', 'Europe/Amsterdam', 'Europe/Rome'
    ];
    
    let filteredTimezones = commonTimezones;
    if (search) {
      const searchTerm = (search as string).toLowerCase();
      filteredTimezones = commonTimezones.filter(tz => 
        tz.toLowerCase().includes(searchTerm)
      );
    }
    
    const timezoneInfo = filteredTimezones.map(tz => 
      timeRealmsService.getTimezoneInfo(tz)
    ).filter(info => info !== null);
    
    res.json({
      success: true,
      data: timezoneInfo,
      timestamp: new Date()
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      error: 'Failed to get timezone information',
      timestamp: new Date()
    });
  }
});

// Enhanced START_QUEST action for Council quest
case 'START_QUEST':
  const questId = action.payload.questId;
  
  if (questId === 'global-meeting') {
    // Special handling for Council of Three Realms quest
    const quest = gameState.quests.available.find(q => q.id === questId);
    if (quest) {
      quest.status = 'active';
      gameState.quests.active = quest;
      gameState.quests.available = gameState.quests.available.filter(q => q.id !== questId);
      gameState.player.currentQuest = quest.id;
      gameState.player.status = 'in-quest';
      
      // Generate council quest start narrative with enhanced context
      try {
        const councilNarrative = await generateCouncilQuestNarrative(gameState.player);
        
        result = { 
          quest: quest.title, 
          status: 'started',
          narrative: councilNarrative,
          questInstructions: {
            nextSteps: [
              'Register as a council member',
              'Discover your fantasy character identity',
              'Coordinate with other realm members',
              'Propose or participate in meetings'
            ],
            commands: [
              'mycli council register',
              'mycli council members',
              'mycli council meetings propose',
              'mycli council meetings vote'
            ]
          }
        };
      } catch (error) {
        result = { 
          quest: quest.title, 
          status: 'started',
          narrative: `Welcome to the Council of Three Realms! Your journey into the ancient arts of cross-realm coordination begins now.`
        };
      }
    }
  } else {
    // Handle other quests normally
    // ... existing quest handling code
  }
  break;

async function generateCouncilQuestNarrative(player: any): Promise<string> {
  try {
    const narrativeRequest = {
      type: 'quest-start' as const,
      input: 'Council of Three Realms quest begins',
      context: {
        player,
        gameState: {} as any,
        recentHistory: [],
        currentLocation: 'council chamber',
        timeOfDay: 'dawn' as const,
        weatherMood: 'mystical' as const,
        activeQuest: {
          title: 'Council of Three Realms',
          description: 'Master the ancient arts of timezone coordination and cross-realm collaboration'
        }
      }
    };
    
    const response = await themeService.generateThemedNarrative(narrativeRequest);
    return response.text;
  } catch (error) {
    return `🏰 The ancient bells of the Three Realms toll, calling forth brave coordinators to unite the scattered kingdoms through the mystical arts of scheduling and collaboration. Your quest begins at the ethereal Council Chamber, where time itself bends to the will of those who master its secrets.`;
  }
}
```

### 3.1 Core CouncilMembersService Class

**`packages/engine/src/services/CouncilMembersService.ts`:**
```typescript
import { v4 as uuidv4 } from 'uuid';
import { validateEmail } from 'email-validator';
import { 
  CouncilMember, 
  FantasyCharacter, 
  QuestProgress, 
  MemberPreferences,
  TimezoneInfo,
  SessionAchievement 
} from '@mymcp/types';
import { TimeRealmsService } from './TimeRealmsService';
import { ThemeService } from './ThemeService';

export class CouncilMembersService {
  private members: Map<string, CouncilMember> = new Map();
  private timeRealmsService: TimeRealmsService;
  private themeService: ThemeService;
  
  // Fantasy character generation data
  private characterNames = {
    'Eastern Realm': [
      'Aurelia', 'Cassius', 'Diana', 'Evander', 'Isadora', 'Magnus', 
      'Nova', 'Orion', 'Seraphina', 'Thaddeus', 'Valencia', 'Xavier'
    ],
    'Western Realm': [
      'Atlas', 'Celeste', 'Drake', 'Echo', 'Fiona', 'Griffin', 
      'Harmony', 'Iris', 'Jasper', 'Luna', 'Phoenix', 'Sage'
    ],
    'Northern Realm': [
      'Bjorn', 'Astrid', 'Erik', 'Freya', 'Gunnar', 'Ingrid',
      'Leif', 'Nora', 'Odin', 'Raven', 'Sigrid', 'Thor'
    ]
  };
  
  private titles = [
    'Timekeeper', 'Coordinator', 'Harmonizer', 'Bridge-Builder', 'Negotiator',
    'Scheduler', 'Organizer', 'Facilitator', 'Mediator', 'Synchronizer',
    'Planner', 'Architect', 'Weaver', 'Conductor', 'Ambassador'
  ];
  
  private specializations = [
    'Temporal Mechanics', 'Cross-Realm Communication', 'Meeting Orchestration',
    'Timezone Mastery', 'Diplomatic Relations', 'Schedule Optimization',
    'Team Coordination', 'Conflict Resolution', 'Efficiency Engineering',
    'Collaborative Strategy', 'Time Management', 'Resource Allocation'
  ];
  
  private traits = [
    'Punctual', 'Diplomatic', 'Organized', 'Patient', 'Adaptable',
    'Collaborative', 'Decisive', 'Inclusive', 'Strategic', 'Empathetic',
    'Analytical', 'Creative', 'Reliable', 'Communicative', 'Innovative'
  ];
  
  constructor(timeRealmsService: TimeRealmsService, themeService: ThemeService) {
    this.timeRealmsService = timeRealmsService;
    this.themeService = themeService;
  }
  
  // Member registration and management
  async registerMember(
    realName: string,
    email: string,
    timezone: string,
    preferences?: Partial<MemberPreferences>
  ): Promise<CouncilMember | null> {
    // Validation
    if (!validateEmail(email)) {
      throw new Error('Invalid email address');
    }
    
    const timezoneInfo = this.timeRealmsService.getTimezoneInfo(timezone);
    if (!timezoneInfo) {
      throw new Error('Invalid timezone');
    }
    
    // Check for existing member
    const existingMember = Array.from(this.members.values())
      .find(member => member.email === email);
    
    if (existingMember) {
      throw new Error('Member already registered with this email');
    }
    
    // Generate fantasy character
    const fantasyCharacter = await this.generateFantasyCharacter(realName, timezoneInfo);
    
    // Create member
    const member: CouncilMember = {
      id: uuidv4(),
      realName,
      email,
      timezone,
      fantasyCharacter,
      joinedAt: new Date(),
      questProgress: this.createInitialQuestProgress(),
      preferences: this.createMemberPreferences(preferences)
    };
    
    this.members.set(member.id, member);
    
    console.log(`✅ New council member registered: ${fantasyCharacter.name} of the ${timezoneInfo.realm}`);
    
    return member;
  }
  
  private async generateFantasyCharacter(
    realName: string, 
    timezoneInfo: TimezoneInfo
  ): Promise<FantasyCharacter> {
    const realm = timezoneInfo.realm;
    const namesForRealm = this.characterNames[realm];
    
    // Select character name (with some personalization based on real name)
    const nameIndex = this.hashString(realName) % namesForRealm.length;
    const characterName = namesForRealm[nameIndex];
    
    // Select title and specialization
    const title = this.selectRandomElement(this.titles, realName);
    const specialization = this.selectRandomElement(this.specializations, realName + timezone);
    
    // Generate traits (2-3 per character)
    const characterTraits = this.selectMultipleRandomElements(this.traits, 3, realName);
    
    // Generate backstory using LLM if available
    let backstory = await this.generateBackstory(characterName, realm, specialization);
    
    // Generate quote
    const quote = await this.generateCharacterQuote(characterName, specialization);
    
    // Get character avatar (ASCII art)
    const avatar = this.getCharacterAvatar(realm);
    
    return {
      name: characterName,
      title: `${title} of ${realm}`,
      realm,
      specialization,
      backstory,
      avatar,
      traits: characterTraits,
      quote
    };
  }
  
  private async generateBackstory(
    name: string,
    realm: string,
    specialization: string
  ): Promise<string> {
    try {
      // Use themed narrative generation for backstory
      const narrativeRequest = {
        type: 'character' as const,
        input: `Generate a backstory for ${name}, a ${specialization} expert from ${realm}`,
        context: {
          player: { name, realm, specialization },
          currentLocation: realm.toLowerCase().replace(' realm', ''),
          timeOfDay: 'morning' as const,
          weatherMood: 'mysterious' as const
        } as any
      };
      
      const response = await this.themeService.generateThemedNarrative(narrativeRequest);
      return response.text;
    } catch (error) {
      // Fallback to template-based backstory
      return this.generateTemplateBackstory(name, realm, specialization);
    }
  }
  
  private generateTemplateBackstory(name: string, realm: string, specialization: string): string {
    const templates = [
      `${name} hails from the ${realm}, where they mastered the ancient arts of ${specialization}. Known throughout the realm for their wisdom and dedication to bringing diverse groups together across time and distance.`,
      `Born in the mystical lands of ${realm}, ${name} discovered their calling in ${specialization} during the Great Coordination Crisis. They have since become a legendary figure in cross-realm collaboration.`,
      `${name} serves as a bridge between the realms, using their expertise in ${specialization} to unite council members across vast distances and time differences. Their reputation for fairness and efficiency is known in all three realms.`
    ];
    
    const templateIndex = this.hashString(name + realm) % templates.length;
    return templates[templateIndex];
  }
  
  private async generateCharacterQuote(name: string, specialization: string): Promise<string> {
    const quotes = [
      `"Time may divide the realms, but wisdom unites us all." - ${name}`,
      `"In the harmony of schedules, we find the strength of the council." - ${name}`,
      `"Every timezone tells a story; every meeting writes history." - ${name}`,
      `"True ${specialization.toLowerCase()} brings distant hearts together." - ${name}`,
      `"The council's strength lies not in when we meet, but in how we unite." - ${name}`
    ];
    
    const quoteIndex = this.hashString(name + specialization) % quotes.length;
    return quotes[quoteIndex];
  }
  
  private getCharacterAvatar(realm: string): string {
    // Get realm-appropriate character asset
    try {
      const avatarId = realm === 'Eastern Realm' ? 'wise-sage' : 
                      realm === 'Western Realm' ? 'quest-giver' : 'guardian';
      
      const avatar = this.themeService.renderAsset(avatarId, { width: 30, center: true });
      return avatar || this.getDefaultAvatar(realm);
    } catch {
      return this.getDefaultAvatar(realm);
    }
  }
  
  private getDefaultAvatar(realm: string): string {
    const avatars = {
      'Eastern Realm': `
    ⭐️
   /|\\
    |  
   / \\
  `,
      'Western Realm': `
    🌅
   /|\\
    |  
   / \\
  `,
      'Northern Realm': `
    ❄️
   /|\\
    |  
   / \\
  `
    };
    
    return avatars[realm as keyof typeof avatars] || avatars['Eastern Realm'];
  }
  
  private createInitialQuestProgress(): QuestProgress {
    return {
      stepCompleted: {
        'join-council': true, // Completed by registering
        'attend-first-meeting': false,
        'propose-meeting': false,
        'facilitate-discussion': false,
        'resolve-timezone-conflict': false
      },
      meetingsAttended: 0,
      votingParticipation: 0,
      leadershipActions: 0,
      collaborationScore: 100 // Starting score
    };
  }
  
  private createMemberPreferences(preferences?: Partial<MemberPreferences>): MemberPreferences {
    return {
      preferredMeetingTimes: preferences?.preferredMeetingTimes || [
        { startHour: 9, endHour: 17, timezone: 'local' }
      ],
      availableDays: preferences?.availableDays || ['monday', 'tuesday', 'wednesday', 'thursday', 'friday'],
      timezoneFriendly: preferences?.timezoneFriendly ?? true,
      notificationMethods: preferences?.notificationMethods || ['email'],
      meetingDuration: preferences?.meetingDuration || 60
    };
  }
  
  // Member management
  getMember(memberId: string): CouncilMember | null {
    return this.members.get(memberId) || null;
  }
  
  getMemberByEmail(email: string): CouncilMember | null {
    return Array.from(this.members.values())
      .find(member => member.email === email) || null;
  }
  
  getAllMembers(): CouncilMember[] {
    return Array.from(this.members.values());
  }
  
  getMembersByRealm(realm: 'Eastern Realm' | 'Western Realm' | 'Northern Realm'): CouncilMember[] {
    return Array.from(this.members.values())
      .filter(member => member.fantasyCharacter.realm === realm);
  }
  
  updateMemberPreferences(memberId: string, preferences: Partial<MemberPreferences>): boolean {
    const member = this.members.get(memberId);
    if (!member) return false;
    
    member.preferences = { ...member.preferences, ...preferences };
    return true;
  }
  
  updateQuestProgress(
    memberId: string, 
    stepKey: string, 
    completed: boolean = true
  ): boolean {
    const member = this.members.get(memberId);
    if (!member) return false;
    
    member.questProgress.stepCompleted[stepKey] = completed;
    
    // Update related stats
    if (stepKey === 'attend-first-meeting' && completed) {
      member.questProgress.meetingsAttended++;
    }
    
    if (stepKey.includes('vote') && completed) {
      member.questProgress.votingParticipation++;
    }
    
    if (stepKey.includes('propose') || stepKey.includes('facilitate')) {
      member.questProgress.leadershipActions++;
    }
    
    return true;
  }
  
  // Utility methods
  private selectRandomElement<T>(array: T[], seed: string): T {
    const index = this.hashString(seed) % array.length;
    return array[index];
  }
  
  private selectMultipleRandomElements<T>(
    array: T[], 
    count: number, 
    seed: string
  ): T[] {
    const result: T[] = [];
    const used = new Set<number>();
    
    for (let i = 0; i < count && result.length < array.length; i++) {
      let index;
      do {
        index = this.hashString(seed + i.toString()) % array.length;
      } while (used.has(index));
      
      used.add(index);
      result.push(array[index]);
    }
    
    return result;
  }
  
  private hashString(str: string): number {
    let hash = 0;
    for (let i = 0; i < str.length; i++) {
      const char = str.charCodeAt(i);
      hash = ((hash << 5) - hash) + char;
      hash = hash & hash; // Convert to 32-bit integer
    }
    return Math.abs(hash);
  }
  
  // Analytics and reporting
  getCouncilStatistics() {
    const members = this.getAllMembers();
    const realmCounts = {
      'Eastern Realm': 0,
      'Western Realm': 0,
      'Northern Realm': 0
    };
    
    let totalMeetingsAttended = 0;
    let totalVotingParticipation = 0;
    let totalLeadershipActions = 0;
    
    members.forEach(member => {
      realmCounts[member.fantasyCharacter.realm]++;
      totalMeetingsAttended += member.questProgress.meetingsAttended;
      totalVotingParticipation += member.questProgress.votingParticipation;
      totalLeadershipActions += member.questProgress.leadershipActions;
    });
    
    return {
      totalMembers: members.length,
      realmDistribution: realmCounts,
      averageMeetingsAttended: members.length > 0 ? totalMeetingsAttended / members.length : 0,
      averageVotingParticipation: members.length > 0 ? totalVotingParticipation / members.length : 0,
      averageLeadershipActions: members.length > 0 ? totalLeadershipActions / members.length : 0,
      mostActiveRealm: Object.entries(realmCounts).reduce((a, b) => a[1] > b[1] ? a : b)[0]
    };
  }
  
  // Achievement system
  checkAndAwardAchievements(memberId: string): SessionAchievement[] {
    const member = this.members.get(memberId);
    if (!member) return [];
    
    const newAchievements: SessionAchievement[] = [];
    const progress = member.questProgress;
    
    // First Council Achievement
    if (progress.stepCompleted['join-council'] && !this.hasAchievement(memberId, 'first_council')) {
      newAchievements.push({
        id: uuidv4(),
        type: 'first_council',
        name: 'First Council',
        description: 'Joined the Council of Three Realms',
        unlockedBy: memberId,
        unlockedAt: new Date(),
        questPoints: 25
      });
    }
    
    // Timezone Master Achievement
    if (progress.stepCompleted['resolve-timezone-conflict'] && !this.hasAchievement(memberId, 'timezone_master')) {
      newAchievements.push({
        id: uuidv4(),
        type: 'timezone_master',
        name: 'Timezone Master',
        description: 'Successfully resolved timezone scheduling conflicts',
        unlockedBy: memberId,
        unlockedAt: new Date(),
        questPoints: 50
      });
    }
    
    // Meeting Organizer Achievement  
    if (progress.leadershipActions >= 3 && !this.hasAchievement(memberId, 'meeting_organizer')) {
      newAchievements.push({
        id: uuidv4(),
        type: 'meeting_organizer',
        name: 'Meeting Organizer',
        description: 'Demonstrated leadership in organizing council meetings',
        unlockedBy: memberId,
        unlockedAt: new Date(),
        questPoints: 75
      });
    }
    
    return newAchievements;
  }
  
  private hasAchievement(memberId: string, achievementType: string): boolean {
    // This would typically check against a stored achievements list
    // For now, simplified implementation
    return false;
  }
}