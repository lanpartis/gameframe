---
name: gameframe
status: backlog
created: 2025-09-16T06:32:31Z
progress: 0%
prd: .claude/prds/gameframe.md
github: [Will be updated when synced to GitHub]
---

# Epic: gameframe

## Overview

Gameframe is a browser-based Adventure Visual Novel (AVG) framework that enables non-technical writers to create interactive stories using YAML configuration. The implementation will be a client-side only application using vanilla JavaScript to maintain the lightweight, dependency-free requirements specified in the PRD. The framework will load stories dynamically from the local `./gameplays/` directory structure and provide a clean reading interface with save/load functionality using browser localStorage.

## Architecture Decisions

### Core Technology Stack
- **Client-Side Only**: Pure browser-based implementation using HTML5, CSS3, and vanilla JavaScript
- **No External Dependencies**: Avoid frameworks like React/Vue to keep bundle size under 500KB
- **YAML Processing**: Use `js-yaml` library (~40KB) for YAML parsing - the only external dependency
- **File System Access**: Use modern File System Access API where available, fallback to drag-and-drop file input
- **State Management**: Simple JavaScript objects with localStorage persistence

### Design Patterns
- **Module Pattern**: Organize code into logical modules (Engine, Parser, UI, Storage)
- **Event-Driven**: Use custom events for loose coupling between components
- **Singleton Pattern**: Single game engine instance managing the entire game state
- **Template Method**: Standardized story format with extensible scene types

### Data Architecture
- **YAML-First**: Stories defined entirely in human-readable YAML files
- **State Machine**: Game progression managed as a state machine with current scene and variables
- **Immutable State**: Game state objects are immutable to prevent unintended side effects
- **Validation Layer**: Client-side validation of YAML syntax and story logic before gameplay

## Technical Approach

### Frontend Components

#### HTML Structure
- **Single Page Application**: All functionality in `index.html`
- **Semantic HTML5**: Use proper elements for accessibility
- **Progressive Enhancement**: Basic functionality works without JavaScript
- **Responsive Design**: Mobile-first approach with CSS Grid/Flexbox

#### CSS Architecture
- **Component-Based Styles**: Organized by UI component
- **CSS Custom Properties**: For theming and consistent design tokens
- **Mobile-First Media Queries**: Responsive breakpoints for different screen sizes
- **Accessibility**: High contrast modes, screen reader support, keyboard navigation

#### JavaScript Modules

**Engine Core (`js/engine.js`)**
- Game state management (current scene, variables, history)
- Scene transition logic
- Choice processing and navigation
- Event system for UI updates

**Story Parser (`js/parser.js`)**
- YAML file parsing and validation
- Story structure validation
- Scene object creation
- Error handling and reporting

**UI Manager (`js/ui.js`)**
- DOM manipulation for scene rendering
- Choice button creation and event handling
- Save/load interface management
- Story browser interface

**Storage Manager (`js/storage.js`)**
- localStorage operations for game saves
- Save slot management
- Auto-save functionality
- Data serialization/deserialization

### File System Integration

#### Local File Loading
- **File System Access API**: Modern browsers for direct directory access
- **Fallback File Input**: Drag-and-drop or file selection for older browsers
- **Story Discovery**: Scan `./gameplays/` directory for YAML files
- **Error Handling**: Graceful degradation when file access is restricted

#### Story Format Processing
- **YAML Validation**: Syntax checking and schema validation
- **Scene Parsing**: Convert YAML to internal scene objects
- **Choice Logic**: Handle conditional choices and variable references
- **Metadata Extraction**: Title, author, description for story browser

### Game State Management

#### State Object Structure
```javascript
{
  currentScene: 'start',
  variables: {},
  history: [],
  metadata: {
    storyTitle: 'Story Name',
    startTime: timestamp,
    playTime: 0
  }
}
```

#### Save System
- **Auto-Save**: Automatic saves on scene transitions
- **Manual Saves**: User-initiated saves to named slots
- **Save Validation**: Ensure saved state is valid and complete
- **Migration Support**: Handle story format changes

## Implementation Strategy

### Phase 1: Core Framework (Tasks 1-3)
1. **Project Setup**: Create directory structure and basic HTML/CSS
2. **Engine Foundation**: Implement core game engine and state management
3. **YAML Parser**: Integrate js-yaml and create story validation

**Risk Mitigation**:
- Test browser compatibility early
- Implement robust error handling for YAML parsing
- Use progressive enhancement for file access

### Phase 2: Game Features (Tasks 4-6)
4. **Scene System**: Implement scene rendering and choice navigation
5. **Storage System**: Build save/load functionality with localStorage
6. **File Management**: Add story browser and file loading

**Risk Mitigation**:
- Implement comprehensive testing for state management
- Provide clear error messages for save/load failures
- Fallback solutions for restricted file environments

### Phase 3: Polish & Documentation (Tasks 7-8)
7. **Demo Story**: Create complete example story in `./gameplays/demo/`
8. **Documentation**: Write comprehensive README and usage guide

**Risk Mitigation**:
- User testing with non-technical writers
- Documentation review for clarity and completeness
- Performance optimization for story loading

## Task Breakdown Preview

- [ ] **Project Setup**: Create directory structure, HTML skeleton, CSS foundation
- [ ] **Core Engine**: Implement game state management, scene navigation, event system
- [ ] **Story Parser**: YAML parsing, validation, scene object creation
- [ ] **Scene System**: Text rendering, choice display, navigation logic
- [ ] **Storage System**: localStorage integration, save/load UI, auto-save
- [ ] **File Management**: Story browser, file loading, error handling
- [ ] **Demo Story**: Complete interactive story showcasing all features
- [ ] **Documentation**: README with creation guide, troubleshooting, examples

## Dependencies

### External Dependencies
- **js-yaml**: JavaScript YAML parser library (npm package)
- **Modern Browser**: Chrome, Firefox, Safari, Edge (last 2 versions)
- **File System Access API**: For direct directory access (optional fallback)

### Internal Dependencies
- **Game Engine Core**: Foundation for all other components
- **Story Parser**: Required before scene system implementation
- **UI Components**: Dependent on engine state management
- **Documentation**: Dependent on complete feature implementation

### Prerequisite Work
- Local development environment with live server
- Basic understanding of YAML format
- Modern web browser for testing

## Success Criteria (Technical)

### Performance Benchmarks
- **Bundle Size**: Complete framework under 500KB (including js-yaml)
- **Load Time**: Stories load and parse in under 2 seconds
- **Response Time**: Choice navigation under 100ms
- **Save/Load**: Operations complete in under 500ms

### Quality Gates
- **Code Coverage**: 80% test coverage for critical paths
- **Accessibility**: WCAG 2.1 AA compliance for reading interface
- **Browser Support**: Works on latest Chrome, Firefox, Safari, Edge
- **Error Handling**: Graceful degradation for all failure modes

### Acceptance Criteria
- **Story Creation**: Non-technical user can create story in under 1 hour
- **File Loading**: Stories load from local directory or file input
- **Gameplay**: Complete playthrough with branching choices works
- **Save System**: Progress persists across browser sessions
- **Documentation**: Clear instructions for story creation and usage

## Estimated Effort

### Timeline: 2-3 Weeks (MVP)
- **Week 1**: Tasks 1-3 (Core framework foundation)
- **Week 2**: Tasks 4-6 (Game features and polish)
- **Week 3**: Tasks 7-8 (Demo story and documentation)

### Resource Requirements
- **Single Developer**: Full-stack capability needed
- **Technology Stack**: HTML5, CSS3, vanilla JavaScript
- **Testing**: Multiple browsers and mobile devices
- **Tools**: Text editor, modern web browser, local server

### Critical Path Items
1. YAML parser integration (dependency for most features)
2. File system access implementation (required for story loading)
3. State management system (foundation for all gameplay)
4. Story browser UI (required for user to access stories)

### Risk Factors
- **File Access**: Browser compatibility for local file reading
- **YAML Complexity**: Error handling for malformed story files
- **State Management**: Ensuring game state consistency across saves
- **Mobile Experience**: Responsive design for various screen sizes

## Tasks Created
- [ ] 001.md - Project Setup (parallel: true, 3 hours)
- [ ] 002.md - Core Engine Foundation (parallel: true, 4 hours)
- [ ] 003.md - YAML Parser Integration (parallel: true, 3 hours)
- [ ] 004.md - Scene System Implementation (parallel: true, 5 hours)
- [ ] 005.md - Storage System (parallel: true, 4 hours)
- [ ] 006.md - File Management (parallel: true, 4 hours)
- [ ] 007.md - Demo Story Creation (parallel: true, 3 hours)
- [ ] 008.md - Documentation (parallel: true, 4 hours)

**Total tasks: 8**
**Parallel tasks: 8** (organized in 3 dependency tiers)
**Sequential tasks: 0** (all tasks can run in parallel within their tiers)
**Estimated total effort: 30 hours**

### Task Tiers:
- **Tier 1 (Foundation)**: Tasks 001-003 - Can run immediately in parallel
- **Tier 2 (Features)**: Tasks 004-006 - Can run in parallel after Tier 1 complete
- **Tier 3 (Completion)**: Tasks 007-008 - Can run in parallel after Tier 2 complete