#### Design Language Requirements
**Primary Design Inspiration:**
- **Notion Web Application**: Ultra-clean, minimal interface with focus on content
- **Notion Mail**: Simplified email interface with essential elements only
- **Design Philosophy**: "Less is more" - eliminate visual noise and unnecessary elements
- **White Space**: Generous spacing between elements for breathing room
- **Typography**: Clean, readable fonts with clear hierarchy
- **Color Usage**: Minimal color palette - mostly grays, whites, with subtle accent colors
- **Explicitly Avoid**: Outlook interface design, traditional desktop email clients, cluttered interfaces

**Simplicity Principles:**
- **Essential Elements Only**: Every UI element must serve a clear purpose
- **Hidden Complexity**: Advanced features accessible but not visually prominent
- **Clean Lines**: Minimal borders, subtle shadows, smooth corners
- **Consistent Spacing**: Uniform padding and margins throughout the application
- **Subtle Interactions**: Gentle hover states and transitions
- **Content-First**: UI chrome should never compete with email content
- **Privacy Messaging**: Subtle privacy indicators throughout interface#### Interactive Elements
**Design Standards:**
- **Button Styling**: Modern, subtle buttons following web design trends
- **Form Elements**: Clean input fields and dropdowns (Notion-style forms)
- **Modal Design**: When necessary, clean overlay modals (not heavy dialog boxes)
- **Loading States**: Subtle progress indicators and loading animations
- **Error States**: Clean, informative error messages without system-style alerts
- **Success Feedback**: Subtle confirmation states for user actions
- **Hover States**: Consistent hover feedback across all interactive elements# Camel - Local AI Email Assistant - Technical Specification

## Project Overview
**Camel** is a native macOS application that processes incoming emails using local AI models to categorize, prioritize, and draft responses. The app operates entirely offline after initial setup, ensuring complete privacy and security. Camel is designed for busy professionals receiving 100+ emails daily who need intelligent email processing without compromising privacy.

## Core Problem Statement
Busy professionals receiving high-volume emails struggle to:
- Stay on top of important messages across their entire email history
- Filter out noise and clutter from any time period
- Find specific conversations or topics from months or years ago
- Respond promptly to emails requiring action
- Maintain organized email workflows across multiple email accounts
- Keep email accounts separate without mixing data

## Key Principles
- **Account Isolation**: Each email account operates in complete isolation with no data mixing
- **Tab-Based Interface**: Multiple email accounts managed through separate tabs
- **Local-First**: All processing happens on-device using local AI models
- **Privacy-Focused**: No data leaves the user's machine
- **Open Source**: Fully transparent and community-driven
- **macOS Native**: Optimized for macOS with native UI/UX
- **User Control**: Manual override capabilities for all AI decisions

## Technical Stack

### Platform & Framework
- **Platform**: macOS 12.0+ (Monterey and later)
- **Language**: Swift 5.7+
- **UI Framework**: SwiftUI 4.0+
- **Database**: SQLite with SQLCipher for encryption (separate databases per account)
- **AI Model**: Qwen 2.5 7B (via Ollama integration)
- **Vector Search**: Local vector database for semantic search (account-scoped)
- **Package Manager**: Swift Package Manager

### AI Model Specification

#### Chosen Model: Qwen 2.5 7B
**Technical Justification:**
- **Hardware Compatibility**: Runs efficiently on M1 MacBook Air with 8GB RAM
- **Context Window**: 128K tokens - handles long email threads and conversations
- **Structured Data**: Exceptional performance with JSON and complex data parsing
- **Performance**: ~2-3 seconds per email processing on baseline hardware
- **Licensing**: Apache 2.0 - completely permissive for open-source distribution
- **Distribution**: Via Ollama (`ollama pull qwen2.5:7b`)

**Minimum Hardware Requirements:**
- M1 MacBook Air with 8GB RAM (baseline)
- 4GB free storage for model
- macOS 12.0 or later

## Application Architecture

### Core Application Structure
```
CamelEmailAssistant/
├── App/
│   ├── CamelApp.swift                        // Main app entry point
│   └── ContentView.swift                     // Root view controller
├── Models/
│   ├── Email.swift                           // Email data model with starring
│   ├── EmailAccount.swift                    // Account management model
│   ├── EmailCategory.swift                   // Category model (user-editable)
│   ├── UserProfile.swift                     // User preferences per account
│   ├── AIResponse.swift                      // AI-generated responses
│   ├── QueryResult.swift                     // Search and chat results
│   └── VectorChunk.swift                     // Vector search chunks (account-scoped)
├── Services/
│   ├── DatabaseService.swift                 // SQLite operations (multi-account)
│   ├── EmailAccountService.swift             // Multi-account tab management
│   ├── EmailImportService.swift              // Email file import (batch processing)
│   ├── EmailForwardingService.swift          // Handle forwarded emails (individual)
│   ├── AIProcessingService.swift             // Qwen 2.5 integration
│   ├── EmailIntelligenceService.swift        // Vector search & RAG (account-scoped)
│   ├── EmailChatService.swift                // Conversational interface per account
│   ├── CategoryService.swift                 // Email categorization management
│   └── EmailActionService.swift              // Starring, manual categorization
├── Views/
│   ├── MainTabView.swift                     // Multi-account tab interface
│   ├── AccountTabView.swift                  // Individual account tab component
│   ├── EmailListView.swift                   // Main email list (per account)
│   ├── EmailDetailView.swift                 // Email content view with actions
│   ├── ChatView.swift                        // Email chat interface (account-scoped)
│   ├── QueryView.swift                       // Search and query interface
│   ├── SettingsView.swift                    // App preferences
│   ├── ImportView.swift                      // Email import interface
│   ├── AccountSetupView.swift                // New account creation
│   └── ResponseDraftView.swift               // AI response drafting
├── Utilities/
│   ├── EmailParser.swift                     // Parse email formats (.mbox, .pst, .eml)
│   ├── VectorDatabase.swift                  // Local vector storage (account-isolated)
│   ├── EmbeddingService.swift                // Text embedding generation
│   ├── FileManager+Extensions.swift          // File handling utilities
│   └── String+Extensions.swift               // String manipulation utilities
└── Resources/
    ├── Info.plist
    └── Localizable.strings
```

## Data Models Specification

### Email Data Model
**Core Properties:**
- Unique identifier (UUID)
- Message ID for deduplication
- Subject, sender, recipient information
- Email content (plain text and HTML)
- Received date for chronological ordering
- AI-assigned importance level (High, Medium, Low, Noise)
- User-assignable category (manually changeable)
- Response requirement flag (AI-determined)
- Processing status
- Attachment metadata
- AI-generated summary
- Suggested response content
- Vector indexing status
- Source type (imported vs forwarded)
- **Star status (user-controlled, Gmail-style)**
- **Account association (isolation)**

### Email Account Model
**Core Properties:**
- Unique identifier
- Email address (primary key for routing)
- Display name for tab interface
- Active status
- Creation and last sync timestamps
- Total email count
- Unread count for tab badges
- Starred count for quick access

### Category System
**Built-in Categories:**
- Important (red)
- Action Required (orange)
- Newsletter (blue)
- Social (green)
- Promotions (purple)
- Updates (gray)

**User Capabilities:**
- Manual category reassignment
- Custom category creation
- Category-based filtering
- Color-coded visual organization

### Vector Search Model
**Requirements:**
- Account-isolated vector storage
- Email content chunking (512 tokens max)
- Embedding generation for semantic search
- Metadata preservation (date, sender, category)
- Cross-reference to original emails

## Core Functionality Specifications

### Multi-Account Management

#### Account Isolation Requirements
- **Complete Data Separation**: Each account maintains separate SQLite database
- **Independent Processing**: AI operations scoped to current account only
- **Isolated Vector Search**: Search and chat limited to active account
- **No Cross-Account Features**: No unified inbox or cross-account search
- **Tab-Based Interface**: Browser-like tabs for account switching

#### Tab Interface Specifications
- **Visual Design**: Horizontal scrolling tab bar at top of interface
- **Tab Content**: Account display name or email address
- **Unread Badges**: Count of unread emails per account
- **Add Account Button**: Plus icon for new account creation
- **Active State**: Visual distinction for currently selected account
- **Tab Switching**: Instant context switching between accounts

### Email Processing Strategy

#### Import Processing (Batch Mode)
**Supported Formats:**
- Gmail: .mbox export files
- Outlook: .pst and .ost files
- Individual: .eml files
- Thunderbird: .mbox format

**Processing Requirements:**
- **Chronological Preservation**: Import emails in original date order
- **Batch Size**: Process 15-20 emails per batch
- **Processing Delays**: 2-3 second delays between batches
- **Progress Tracking**: Real-time progress indicators
- **Account Association**: All imported emails linked to specific account
- **AI Processing**: Categorization, importance scoring, vector indexing
- **Error Handling**: Graceful handling of corrupted or invalid emails

#### Live Email Processing (Individual Mode)
**Real-Time Requirements:**
- **Email Forwarding Integration**: Process forwarded emails as they arrive
- **Account Routing**: Route emails to correct account based on recipient
- **Processing Speed**: 2-3 seconds per email
- **Background Processing**: Non-blocking UI operations
- **Immediate Indexing**: Vector database updates for instant searchability

### Email Intelligence System

#### Vector Search Architecture
**Technical Requirements:**
- **Local Vector Database**: On-device storage with account isolation
- **Embedding Generation**: Create semantic embeddings for all email content
- **Chunk Management**: Split long emails into searchable segments
- **Similarity Search**: Semantic matching across account's email history
- **Performance Targets**: 
  - Simple queries: 5-15 seconds
  - Complex queries: 15-30 seconds
  - List queries: 20-45 seconds
  - Maximum timeout: 60 seconds

#### Query Capabilities
**Supported Query Types:**
- **Natural Language Search**: "Find emails about AWS support"
- **Action-Based Queries**: "Show me emails I need to reply to"
- **Temporal Queries**: "Important emails from last month"
- **Sender-Based Queries**: "All conversations with John"
- **Topic Clustering**: "Group emails by project"

#### Chat Interface Specifications
**Conversational Requirements:**
- **Account-Scoped Context**: Chat limited to current account's emails
- **Conversation Memory**: Maintain chat history within session
- **Source Attribution**: Show which emails inform each response
- **Follow-Up Suggestions**: AI-generated conversation continuations
- **Performance**: Responses within 30 seconds for most queries

### User Interface Specifications

#### Main Application Interface
**Layout Requirements:**
- **Top Tab Bar**: Horizontal scrolling account tabs
- **Three-Panel Layout**: Sidebar, email list, detail view
- **Responsive Design**: Adaptive to different screen sizes
- **Keyboard Shortcuts**: Standard macOS navigation shortcuts

#### Email List Interface
**Display Requirements:**
- **Chronological Ordering**: Newest emails at top (imported and forwarded mixed)
- **Visual Distinction**: Clear sender, subject, date information
- **Star Indicators**: Prominent star icons (Gmail-style, not Outlook flags)
- **Category Badges**: Color-coded category indicators
- **Importance Markers**: Visual importance level indicators
- **Response Indicators**: Icons for emails requiring replies
- **Preview Text**: AI-generated summaries when available

#### Email Detail View
**Content Requirements:**
- **Full Email Display**: Complete email content with formatting
- **Action Buttons**: Star, categorize, respond, archive
- **AI Insights Panel**: Summary, importance reasoning, response suggestions
- **Manual Override Controls**: Category dropdown, importance adjustment
- **Attachment Handling**: Secure attachment viewing and extraction

#### Category Management
**User Control Requirements:**
- **Manual Assignment**: Drag-and-drop or menu-based category changes
- **Override AI Decisions**: User choices take precedence over AI
- **Visual Feedback**: Immediate UI updates for category changes
- **Bulk Operations**: Multi-select category assignments
- **Custom Categories**: User-created categories with custom colors

#### Starring System
**Visual Design Requirements:**
- **Gmail-Style Star Icons**: Use star icon terminology and styling (not Outlook's flag)
- **Star States**: Clear filled vs outlined star icons with smooth transitions
- **Interactive Feedback**: Immediate visual feedback when starring/unstarring
- **Star Filtering**: Clean toggle interface for showing only starred emails
- **Color Consistency**: Yellow star icons following Gmail's visual language
- **Hover States**: Subtle hover effects for star interaction discovery

### Response Generation System

#### AI Response Drafting
**Capabilities:**
- **Context-Aware Generation**: Responses based on original email content
- **User Profile Integration**: Incorporate user's writing style and information
- **Multiple Options**: Generate several response alternatives
- **Editing Interface**: Built-in editor for response refinement
- **Export Options**: Copy to clipboard or save as draft

#### User Profile Integration
**Profile Elements:**
- **Personal Information**: Name, title, company, contact details
- **Calendar Integration**: Availability and meeting links
- **LinkedIn Profile**: Professional context
- **Writing Samples**: Examples for style mimicking
- **Response Templates**: Common response patterns

### Performance Requirements

#### Processing Speed Targets
- **Individual Email Processing**: 2-3 seconds (live forwarded emails)
- **Batch Import Processing**: 15-20 emails per minute (with delays)
- **Simple Queries**: 5-15 seconds ("Find AWS emails")
- **Complex Queries**: 15-30 seconds ("Action items from last month")
- **List Queries**: 20-45 seconds ("All emails needing replies")
- **Account Switching**: Instant tab switching with lazy loading
- **Maximum Timeout**: 60 seconds (then show partial results)

#### Memory Management
- **Baseline Compatibility**: M1 MacBook Air with 8GB RAM
- **Model Memory**: ~4GB for Qwen 2.5 7B
- **Database Efficiency**: Optimized SQLite operations per account
- **Vector Storage**: Compressed embeddings for space efficiency
- **UI Responsiveness**: Background processing for all AI operations

#### Storage Optimization
- **Account Separation**: Individual databases per email account
- **Email Compression**: Efficient storage with deduplication
- **Attachment Handling**: Separate storage with lazy loading
- **Vector Database**: Quantized storage for embeddings
- **Regular Maintenance**: Database cleanup and optimization

### Security & Privacy Requirements

#### Data Encryption
- **At-Rest Encryption**: All email content encrypted using SQLCipher
- **Account Isolation**: Separate encryption keys per account
- **Vector Database Security**: Encrypted embedding storage
- **Key Management**: macOS Keychain integration for key storage
- **No Plaintext Storage**: Zero plaintext email content on disk

#### Network Security
- **Zero Network Calls**: No outbound connections after model download
- **Local Processing Only**: All AI operations happen on-device
- **Secure Email Forwarding**: IMAP/POP3 secure protocols only
- **No Telemetry**: Zero usage data collection or analytics

#### File System Security
- **Application Sandboxing**: Minimal file system access
- **Secure Import Handling**: Safe processing of email export files
- **Temporary File Cleanup**: Secure deletion of temporary files
- **User Data Control**: User-controlled data location and management

### Email Import & Format Support

#### Supported Email Formats
**Gmail Export Support:**
- **.mbox format**: Standard Gmail Takeout format
- **Label preservation**: Maintain Gmail labels as categories
- **Attachment handling**: Extract and store attachments securely
- **Thread reconstruction**: Rebuild conversation threads

**Outlook Export Support:**
- **.pst files**: Outlook Personal Storage format
- **.ost files**: Outlook Offline Storage format
- **Folder structure**: Preserve Outlook folder organization
- **Calendar integration**: Extract meeting-related emails

**Universal Format Support:**
- **.eml files**: Individual email files
- **Thunderbird exports**: .mbox compatibility
- **Batch processing**: Handle multiple files simultaneously

#### Import Process Requirements
- **Account Association**: Import emails to specific account tab
- **Chronological Processing**: Maintain original email timestamps
- **Duplicate Detection**: Prevent duplicate email imports
- **Progress Tracking**: Real-time import progress indicators
- **Error Recovery**: Graceful handling of corrupted files
- **Background Processing**: Non-blocking import operations

### Testing Requirements

#### Comprehensive Testing Strategy
**Unit Testing:**
- **Database Operations**: SQLite CRUD operations with encryption
- **Email Parsing**: All supported email formats (.mbox, .pst, .eml)
- **AI Service Integration**: Qwen 2.5 7B and Qwen2.5-VL model responses
- **Vector Search**: Embedding generation and similarity search accuracy
- **OCR Processing**: Text extraction from various document types
- **Category Matching**: AI categorization and user learning algorithms
- **Search Functionality**: Both keyword and semantic search results
- **Storage Management**: 5GB monitoring and cleanup suggestions

**Integration Testing:**
- **End-to-End Workflows**: Complete email import and processing pipeline
- **Email Forwarding**: Live email processing from forwarded sources
- **Multi-Account Operations**: Account isolation and data separation
- **Bulk Operations**: Large-scale email processing and selection
- **Search Performance**: Query performance with large datasets (100K+ emails)
- **AI Training**: User teaching workflows and retroactive re-labeling
- **Cross-Component**: Vector search, AI processing, and database integration

**Performance Testing:**
- **Load Testing**: Performance with 100K+ emails per account
- **Memory Testing**: Memory usage under heavy AI processing loads
- **Storage Testing**: Large attachment handling and OCR processing
- **Concurrent Operations**: Multiple AI operations running simultaneously
- **Search Performance**: Query response times with large datasets
- **Import Speed**: Batch processing performance with various file sizes
- **Resource Monitoring**: CPU, memory, and disk usage optimization

#### Security & Privacy Testing
**Security Validation:**
- **Encryption Testing**: Data-at-rest encryption with SQLCipher
- **Attachment Security**: Malware detection and dangerous file blocking
- **Network Security**: Secure email forwarding protocol validation
- **Authentication**: OAuth2 and credential storage security
- **Sandbox Compliance**: macOS sandboxing and permission validation
- **Privacy Verification**: Confirm no data leaves device during processing

**Accessibility Testing:**
- **VoiceOver Compatibility**: Complete screen reader navigation
- **Keyboard Navigation**: Full functionality without mouse input
- **Visual Accessibility**: High contrast and font scaling support
- **Motor Accessibility**: Large click targets and timeout accommodations
- **WCAG 2.1 AA Compliance**: Regular accessibility audit compliance

#### User Experience Testing
**Usability Testing:**
- **Onboarding Flow**: First-time user experience and setup completion
- **Feature Discovery**: How users find and adopt advanced features
- **Error Recovery**: User ability to recover from common error scenarios
- **Performance Perception**: User satisfaction with AI processing speeds
- **Mobile Testing**: Interface responsiveness across different screen sizes

**Real-World Testing:**
- **Beta Program**: Structured testing with real users and email datasets
- **Device Compatibility**: Testing across M1, M2, M3, M4 Mac models
- **macOS Versions**: Compatibility testing across supported macOS versions
- **Email Volume Testing**: Testing with various email volume scenarios
- **Multi-Account Testing**: Real-world multi-account usage patterns

### Distribution & Download Tracking

#### Download Analytics Requirements
**Data Collection (Pre-Installation Only):**
- Download timestamp and count
- App version downloaded
- User's country and timezone
- User's local time and Hong Kong time
- Device information (macOS version, device type, chip architecture)
- Browser information
- Visit source (direct, search, social, referral)
- Return visitor status
- Decision time (page load to download click in seconds)

**Privacy Compliance:**
- **No Post-Download Tracking**: Zero analytics after installation
- **Geographic Data Only**: Country-level location data
- **Anonymous Collection**: No personally identifiable information
- **Transparent Collection**: Clear disclosure of data collected

#### Website Strategy
- **Single Landing Page**: Combined information and download page
- **Decision Time Tracking**: Measure user engagement time
- **Source Attribution**: Track referral sources and marketing effectiveness
- **No Usage Analytics**: Only download metrics, no app telemetry

### Open Source Strategy

#### Repository Management
- **License**: MIT for maximum adoption and commercial use
- **Public Repository**: GitHub with comprehensive documentation
- **Contribution Guidelines**: Clear process for community contributions
- **Code of Conduct**: Inclusive community standards
- **Issue Tracking**: Public issue management and feature requests

#### Community Engagement
- **Documentation**: Complete setup, usage, and development guides
- **Support Channels**: Discord/forum for user support
- **Release Management**: Regular versioned releases with changelogs
- **Security Reporting**: Responsible disclosure process for security issues

### Development Phases

#### Phase 1: Foundation (Weeks 1-3)
- Core SwiftUI application structure
- Multi-account data models and database schema
- Basic email parsing for supported formats
- Qwen 2.5 integration via Ollama
- Account creation and management interface

#### Phase 2: Email Processing (Weeks 4-6)
- Batch import system for all supported formats
- Individual email processing for forwarded emails
- AI categorization and importance scoring
- Vector embedding and indexing system
- Account-isolated processing pipeline

#### Phase 3: Search & Intelligence (Weeks 7-9)
- Vector search implementation with account scoping
- Query interface for natural language searches
- Chat system with conversation memory
- Email intelligence features (action items, summaries)
- Performance optimization for search operations

#### Phase 4: User Interface (Weeks 10-12)
- Multi-account tab interface
- Email list with starring and manual categorization
- Email detail view with AI insights
- Category management and user controls
- Settings and user profile management

#### Phase 5: Advanced Features (Weeks 13-15)
- Response generation with user profile integration
- Advanced query capabilities and filtering
- Import/export functionality
- Performance monitoring and optimization
- Error handling and recovery systems

#### Phase 6: Polish & Release (Weeks 16-18)
- Comprehensive testing and bug fixes
- UI/UX refinements and accessibility improvements
- Documentation and help system
- Security audit and privacy verification
- Download tracking implementation
- Open-source repository preparation and release

## Core Features Summary

### Current Phase - Email Processing Assistant
1. **Email Processing Focus** - Digest and organize emails for efficient reading
2. **Multi-Account Tab System** - Each email account in isolated tabs
3. **Import-Based Workflow** - Works with exported emails from existing clients
4. **Email Forwarding Integration** - Process forwarded emails from current providers

### Storage and Performance  
5. **Storage Monitoring** - 5GB limit per account with declutter suggestions
6. **Performance Optimization** - 50/100 results pagination for optimal speed
7. **OCR Integration** - Qwen2.5-VL for attachment text extraction and search
8. **Security Scanning** - On-device malware detection for attachments

### Email Organization
9. **Gmail-Style Starring** - Star important emails for quick access
10. **Multi-Tag System** - Multiple tags per email with advanced filtering
11. **Urgency Dot System** - Color-coded urgency indicators (red/yellow/gray)
12. **Manual AI Training** - Teach AI user-specific email patterns
13. **Chronological Display** - Imported and forwarded emails in time order

### Advanced Search & Processing
14. **Dual Search Types** - Keyword (chronological) vs semantic (similarity) search
15. **"/" Shortcut** - Google/YouTube-style search activation
16. **Time-Based Filtering** - Custom date ranges and period selection
17. **Bulk Operations** - Multi-select for tagging, deletion, urgency changes
18. **Selected Email Chat** - AI chat using only chosen emails as context

### AI Intelligence (Current Scope)
19. **Account-Scoped Search** - Find any email within current account history
20. **Conversational Interface** - Chat about emails within current account
21. **Smart Queries** - Natural language email discovery and organization
22. **Response Drafting** - AI-generated responses for copy/paste to email client
23. **Retroactive Re-labeling** - Apply learned patterns to past emails

### Privacy & Development Philosophy
24. **Complete Local Processing** - Zero data leaves the device
25. **M1 MacBook Air Compatible** - Optimized for baseline hardware
26. **Open Source Development** - Fully transparent, community-driven
27. **Notion-Style UI** - Ultra-minimal, clean interface design
28. **Solo-Built Foundation** - Developed with passion and AI assistance
29. **Community-Supported Growth** - Building toward full email management solution

### Future Vision (Roadmap)
30. **Direct Email Sending** - Send responses directly from Camel
31. **Real-Time Email Sync** - Direct IMAP/POP3 integration
32. **Complete Email Client** - Full replacement for traditional email clients
33. **Team Collaboration** - Advanced sharing and collaboration features
34. **Mobile Companion** - iOS app for email insights and management

This comprehensive specification provides detailed requirements for building Camel as a privacy-first, multi-account email intelligence platform that maintains strict account isolation while providing powerful AI-driven email management capabilities.