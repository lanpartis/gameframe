---
name: 创建一个游戏项目gameframe，这个项目是一个网页AVG游戏运行框架。这个游戏的剧情由./gameplays/下的文件夹定义，每一个文件夹对应一个游戏剧情。文件夹中有一个yaml文件，其中存放的是游戏的所有文本，包括所有对话，分支选项，分支开启条件等。文件夹中还有一个assets文件夹，里面存放的是游戏对应的所有图片/音频资源。除了这个文件夹以外，游戏框架包括完整的网页前端，游戏剧情文件的加载模块，游戏内容渲染，加载，保存等功能。先创建游戏框架，然后创建一个示例的游戏剧情，放在./gameplays/demo下。要在Readme中写明完整的游戏剧情文件的创建方法，让其他用户可以根据说明创建自己的游戏剧情来玩。
description: Web-based AVG (Adventure Visual Novel) game framework for non-technical writers to create text-only interactive stories
status: backlog
created: 2025-09-16T06:28:11Z
---

# PRD: Gameframe - Web-based AVG Game Framework

## Executive Summary

Gameframe is a browser-based Adventure Visual Novel (AVG) framework designed specifically for non-technical writers to create interactive stories. The framework provides a simple, accessible platform where writers can focus on storytelling without needing programming skills. The initial MVP focuses on text-only narratives with branching choices, eliminating the complexity of asset management while providing a foundation for future multimedia expansion.

## Problem Statement

### Current Challenges
- **Technical Barrier**: Traditional visual novel creation requires programming knowledge, limiting creative expression for writers
- **Complex Tooling**: Existing game engines are overly complex for simple text-based interactive stories
- **Accessibility Gap**: No accessible platforms specifically designed for non-technical storytellers
- **Distribution Issues**: Difficult for writers to share their interactive stories with readers

### Why Now?
- Growing demand for interactive fiction and reader-driven narratives
- Increased accessibility of web technologies for browser-based applications
- Rising interest from non-technical creators in interactive storytelling
- Need for simple, focused tools that don't require extensive technical training

## User Stories

### Primary User: Story Writer (Non-technical)
**As a writer, I want to:**
- Create interactive stories using only text and simple YAML formatting
- Define branching narratives without learning programming concepts
- Preview my story as I write it
- Save and load my work in progress
- Share my completed story with readers easily

**Acceptance Criteria:**
- Can create a complete story using only a text editor and YAML
- No programming knowledge required
- Story creation process takes less than 30 minutes to learn
- Real-time preview of story flow

### Secondary User: Reader/Player
**As a reader, I want to:**
- Play interactive stories in my web browser
- Make choices that affect the story outcome
- Save my progress and return later
- Easily discover and play different stories

**Acceptance Criteria:**
- No installation required - plays in any modern web browser
- Intuitive interface for reading and making choices
- Progress saved automatically in browser storage
- Simple story selection interface

## Requirements

### Functional Requirements

#### Story Creation System
- **YAML-based Story Format**: Simple, human-readable format for defining stories
- **Character Definition**: Support for multiple characters with names and dialogue
- **Scene Management**: Organize story into scenes with narrative text
- **Choice System**: Present readers with branching options
- **Conditional Logic**: Simple conditions for when choices become available
- **Variable Tracking**: Track story state and reader choices
- **Story Validation**: Check YAML syntax and story logic before playing

#### Game Engine
- **Story Parser**: Load and interpret YAML story files
- **Scene Rendering**: Display text, character dialogue, and choices
- **Choice Processing**: Handle reader selections and navigate story flow
- **State Management**: Track current scene, variables, and story progress
- **Save/Load System**: Persist game state in browser storage
- **Story Browser**: Display available games from `./gameplays/` directory

#### User Interface
- **Clean Reading Interface**: Minimal distraction, focus on text content
- **Choice Display**: Clear presentation of available options
- **Progress Indicators**: Show current position in story
- **Save/Load UI**: Simple interface for managing game saves
- **Story Selection**: Browse and select from available stories

### Non-Functional Requirements

#### Performance
- **Fast Loading**: Stories load in under 2 seconds
- **Responsive UI**: Choices respond immediately to selection
- **Lightweight**: Framework size under 500KB for quick browser loading

#### Usability
- **Zero Learning Curve**: Intuitive interface for both writers and readers
- **Clear Documentation**: Comprehensive guide for story creation
- **Error Handling**: Friendly error messages for invalid YAML or story logic
- **Accessibility**: Support for screen readers and keyboard navigation

#### Compatibility
- **Browser Support**: Works in Chrome, Firefox, Safari, Edge (latest 2 versions)
- **Mobile Responsive**: Readable and playable on mobile devices
- **No Dependencies**: Runs without external libraries or internet connection

## Success Criteria

### Quantitative Metrics
- **Story Creation Time**: New writers can create their first story in under 1 hour
- **Framework Size**: Complete framework under 500KB
- **Loading Time**: Stories load in under 2 seconds
- **Error Rate**: Less than 5% of new stories have syntax errors after following documentation

### Qualitative Metrics
- **User Satisfaction**: Writers report the framework meets their creative needs
- **Story Quality**: Writers can create complex, engaging narratives
- **Ease of Use**: Non-technical users can create stories without assistance
- **Documentation Clarity**: Users can follow documentation without additional help

## Constraints & Assumptions

### Technical Constraints
- **Text-Only MVP**: Initial version supports only text, no images or audio
- **Browser-Based**: Must run entirely in the browser without server requirements
- **Single File Stories**: Each story contained in one YAML file
- **Local Storage**: Game saves stored in browser's local storage

### Resource Constraints
- **Single Developer**: Initial development by one person
- **Limited Timeline**: MVP completion target of 2-3 weeks
- **No Budget**: Open source project using free tools and technologies

### Assumptions
- **Basic YAML Knowledge**: Writers willing to learn simple YAML syntax
- **Modern Browsers**: Users have access to current web browsers
- **Local File Access**: Framework can read files from local `./gameplays/` directory
- **Text-First**: Users accept text-only experience for initial version

## Out of Scope

### Features Not Included in MVP
- **Image/Audio Support**: No character sprites, backgrounds, or sound effects
- **Multi-language Support**: English only for initial release
- **Advanced Branching**: No complex logic loops or nested conditions
- **Character Stats**: No character relationship systems or inventory management
- **Multiplayer**: No collaborative story creation or multiplayer features
- **Cloud Saves**: No cross-device save synchronization
- **Monetization**: No payment processing or premium features

### Technical Limitations
- **No Backend Server**: All processing happens in browser
- **No Database**: Stories stored as local files, not in database
- **No User Accounts**: No authentication or user management
- **No Story Sharing**: No built-in distribution platform

## Dependencies

### External Dependencies
- **Web Browser**: Modern browser with HTML5, CSS3, and JavaScript support
- **YAML Parser**: JavaScript library for parsing YAML story files
- **Local Storage**: Browser's localStorage API for game saves

### Internal Dependencies
- **Story Documentation**: Clear instructions for YAML format usage
- **Example Story**: Complete demo story in `./gameplays/demo/` directory
- **README Documentation**: Comprehensive setup and usage instructions

### Development Dependencies
- **Text Editor**: For writers to create YAML story files
- **Web Server**: Local development server for testing (optional)
- **Version Control**: Git for code management (optional for end users)

## Technical Implementation Details

### Directory Structure
```
gameframe/
├── index.html                 # Main entry point
├── css/                      # Stylesheets
├── js/                       # JavaScript framework
│   ├── engine.js            # Game engine core
│   ├── parser.js            # YAML story parser
│   ├── ui.js                # User interface management
│   └── storage.js           # Save/load functionality
├── gameplays/               # Story directory
│   └── demo/               # Example story
│       ├── story.yaml      # Story definition
│       └── assets/         # Reserved for future assets
└── README.md               # Complete documentation
```

### YAML Story Format
```yaml
title: "My Interactive Story"
author: "Writer Name"
description: "A brief description of the story"

characters:
  - name: "Protagonist"
    color: "blue"
  - name: "Mentor"
    color: "green"

scenes:
  start:
    text: "You wake up in a mysterious room..."
    choices:
      - text: "Look around"
        next: "explore_room"
      - text: "Call for help"
        next: "call_help"

  explore_room:
    text: "You find a strange artifact on the table."
    choices:
      - text: "Touch the artifact"
        next: "touch_artifact"
      - text: "Leave it alone"
        next: "ignore_artifact"
```

## Implementation Timeline

### Phase 1: Core Framework (Week 1)
- Basic HTML structure and CSS styling
- JavaScript game engine foundation
- YAML parser integration
- Simple scene display and choice navigation

### Phase 2: Story Management (Week 2)
- Story loading from `./gameplays/` directory
- Story browser interface
- Save/load functionality using localStorage
- Story validation and error handling

### Phase 3: Demo & Documentation (Week 3)
- Complete demo story in `./gameplays/demo/`
- Comprehensive README documentation
- Bug fixes and optimization
- User testing and feedback integration

## Risk Management

### Technical Risks
- **Browser Compatibility**: Test across multiple browsers early and often
- **YAML Parsing**: Use well-maintained parser library with good error handling
- **Local File Access**: Implement fallback for environments with restricted file access

### User Experience Risks
- **Learning Curve**: Provide extensive examples and templates
- **Error Handling**: Clear, helpful error messages for common mistakes
- **Documentation**: Include step-by-step tutorials and troubleshooting guide

## Future Enhancements

### Phase 2: Multimedia Support
- Character sprite images
- Background scenes
- Sound effects and background music
- Simple animations and transitions

### Phase 3: Advanced Features
- Character relationship systems
- Inventory and item management
- Time-based events
- Multiple language support
- Story statistics and analytics

### Phase 4: Platform Features
- Cloud save synchronization
- User accounts and profiles
- Story sharing and discovery platform
- Collaborative storytelling features
- Monetization options for creators

## Conclusion

Gameframe addresses the growing need for accessible interactive storytelling tools by providing a simple, web-based framework that empowers non-technical writers to create engaging visual novels. By focusing on text-only narratives for the MVP, we can quickly deliver value to users while establishing a foundation for future multimedia enhancements. The project success will be measured by user adoption, story creation rates, and the emergence of a community of interactive fiction writers.