# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Camel is a privacy-focused, local AI email assistant for macOS that processes emails entirely on-device using Qwen 2.5 7B model via Ollama. The app provides multi-account email management through a tab-based interface with complete data isolation between accounts.

## Development Commands

### Project Setup (Swift/macOS)
```bash
# Initialize Swift package
swift package init --type executable --name CamelEmailAssistant

# Build the project
swift build

# Run the application
swift run

# Run tests
swift test

# Build for release
swift build -c release

# Generate Xcode project
swift package generate-xcodeproj
```

### Ollama Integration
```bash
# Install Ollama (required for AI model)
brew install ollama

# Pull required AI model
ollama pull qwen2.5:7b

# Run Ollama server (required before running app)
ollama serve
```

## Architecture Overview

### Core Components

1. **Multi-Account System**: Each email account operates in complete isolation with separate SQLite databases (using SQLCipher for encryption) and vector storage. No data mixing between accounts.

2. **Email Processing Pipeline**: 
   - Batch import from .mbox (Gmail), .pst/.ost (Outlook), .eml files
   - Individual processing for forwarded emails
   - 2-3 second AI processing per email
   - Account-scoped vector indexing for semantic search

3. **AI Integration**: 
   - Qwen 2.5 7B model for categorization, summarization, and response generation
   - Local vector database for semantic search (account-isolated)
   - Processing targets: 5-15 seconds for simple queries, 15-30 seconds for complex queries

4. **UI Framework**: SwiftUI 4.0+ with tab-based interface similar to web browsers, following Notion-style minimal design principles

### Key Technical Decisions

- **Platform**: macOS 12.0+ (native Swift/SwiftUI application)
- **Database**: SQLite with SQLCipher encryption (separate DB per account)
- **AI Model**: Qwen 2.5 7B via Ollama (128K context window, Apache 2.0 license)
- **Search**: Local vector database with semantic embeddings
- **Security**: Complete offline operation after model download, zero network calls

### Project Structure

The application follows a standard SwiftUI MVVM architecture:
- `App/` - Main app entry and root views
- `Models/` - Data models (Email, Account, Category, etc.)
- `Services/` - Business logic (AI processing, database, vector search)
- `Views/` - SwiftUI views (tabs, email list, detail, chat)
- `Utilities/` - Helpers (email parsing, extensions)

## Important Design Requirements

1. **Privacy First**: All processing happens locally. No data leaves the device after initial model download.

2. **Account Isolation**: Each email account must have completely separate data storage and processing. No unified inbox or cross-account features.

3. **Gmail-Style UI**: Use star icons (not Outlook flags), clean minimal interface following Notion design principles.

4. **Performance Baseline**: Must run efficiently on M1 MacBook Air with 8GB RAM.

5. **Storage Limits**: 5GB per account with monitoring and cleanup suggestions.

## Testing Requirements

When implementing features, ensure comprehensive testing for:
- Database operations with encryption
- Email parsing for all supported formats
- AI service integration and response handling
- Vector search accuracy and performance
- Multi-account isolation
- Performance with 100K+ emails per account