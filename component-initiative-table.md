# Initiative Table Component

## Purpose

The Initiative Table is the core feature of the app for managing turn-based encounters. It provides real-time synchronization of game state between GM and players during combat and other turn-based scenarios.

## User Stories Addressed

### GM Stories

- I want to manage encounter participant's (PC's and NPC's) statuses and turn order
- I want to record and reference character information during gameplay
- I want to give players ability to manage their own character data
- I want to direct players when actions are required of them

### Player Stories  

- I want to see up-to-date information about the state of the game
- I want to know when it is my turn
- I want to record and reference information about my character

## Core Features

### Turn Management

- **Turn Order Display** - Visual indication of initiative order
- **Current Turn Highlight** - Clear indication of whose turn it is
- **Turn Navigation** - GM controls to advance/go back turns

### Character Information Display

#### Always Visible (Priority Information)

- Initiative value and turn order position
- Character name and avatar/image
- Current/Max health with visual health bar
- Armor Class (AC)
- Active conditions/status effects

#### Expandable/On-Demand Information

- Character description and race
- Detailed attributes (STR, DEX, CON, etc.)
- Abilities and spells
- Inventory items
- Character backstory/notes

### Permission System

- **GM Permissions**: Full control over all characters and data
- **Player Permissions**: Configurable per-field, per-character basis
  - Example: Players can edit their own health but not view NPC AC
  - Example: GM can hide NPC abilities from all players
- **Real-time Sync**: All changes reflected immediately to all participants

## States & Variations

### Table States

- **Combat Mode**: Full initiative order, turn-based navigation
- **Exploration Mode**: Character info visible, no turn order emphasis
- **Setup Mode**: Adding/removing characters, setting initiatives

### Character Row States

- **Current Turn**: Highlighted with distinct styling
- **Player Character**: Shows edit controls for owned character
- **NPC (GM View)**: Full edit capabilities
- **NPC (Player View)**: Limited information based on permissions
- **Unconscious/Dead**: Visually distinct styling
- **Hidden**: GM can hide characters from players

### Responsive Variations

- **Desktop**: Full table with all priority information visible
- **Tablet**: Condensed columns, some info in expandable sections  
- **Mobile**: Stacked card layout, priority info only, tap to expand

## Wireframes

![Initiative Table - Mobile View](components/initiative-table-mobile.excalidraw.png)

*Note: Need additional wireframes for desktop and different states*

## Interactions

### GM Interactions

- **Click character name**: Edit character details in modal/sidebar
- **Drag & drop**: Reorder initiative (when not in strict turn mode)
- **Right-click character**: Context menu (edit, remove, duplicate)
- **Health adjustment**: Click health bar to modify (+ / - buttons)
- **Condition management**: Add/remove status effects
- **Permission settings**: Configure what each player can see/edit

### Player Interactions

- **Click own character**: Edit allowed fields (health, notes, etc.)
- **View others**: See permitted information only
- **Expand details**: Tap/click to see additional character info
- **Update status**: Modify own character's permitted fields

### Real-time Behaviors

- **Instant updates**: Changes sync immediately across all clients
- **Conflict resolution**: Last-write-wins with optimistic updates
- **Connection status**: Visual indicator when connection is lost
- **Offline mode**: Cache last known state, sync when reconnected

## Technical Notes

### Data Model

```typescript
interface Character {
  id: string;
  name: string;
  initiative: number;
  health: { current: number; max: number };
  armorClass: number;
  image?: string;
  description?: string;
  race?: string;
  conditions: Condition[];
  attributes: Attributes;
  abilities: Ability[];
  inventory: Item[];
  isPlayer: boolean;
  playerId?: string;
  permissions: FieldPermissions;
}

interface FieldPermissions {
  [fieldName: string]: {
    view: 'gm' | 'owner' | 'all';
    edit: 'gm' | 'owner' | 'none';
  };
}
```

### Performance Considerations

- **Virtualization**: For large character lists (100+ characters)
- **Debounced updates**: Prevent excessive network calls during rapid edits
- **Optimistic updates**: Immediate UI response with server confirmation
- **Selective rendering**: Only re-render changed character rows

### Accessibility

- **Keyboard navigation**: Tab through characters, arrow keys for table navigation
- **Screen reader support**: Proper ARIA labels for turn status and character info
- **High contrast**: Ensure turn highlights work with accessibility themes
- **Focus management**: Clear focus indicators, logical tab order

## Related Components

- [Character View](component-character-view.md) - Detailed character information modal
- [Sidebar](component-sidebar.md) - Navigation and quick actions
- [Messaging System](component-messaging.md) - Player-GM communication

## Implementation Complexity

**High** - This is the most complex component due to:

- Real-time synchronization requirements
- Complex permission system
- Multiple user roles and interactions
- Responsive design challenges
- Large data set management
