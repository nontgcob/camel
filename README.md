# Camel - Local AI Email Assistant for macOS

<p align="center">
  <img src="assets/camel-logo.png" alt="Camel Logo" width="200"/>
</p>

<p align="center">
  <strong>Process 100+ daily emails with complete privacy using local AI</strong>
</p>

<p align="center">
  <a href="#features">Features</a> •
  <a href="#installation">Installation</a> •
  <a href="#usage">Usage</a> •
  <a href="#privacy">Privacy</a> •
  <a href="#contributing">Contributing</a> •
  <a href="#license">License</a>
</p>

---

## Overview

Camel is a native macOS application that revolutionizes email management by processing your emails entirely on-device using local AI models. Built for professionals receiving 100+ emails daily, Camel helps you stay on top of important messages, filter out noise, and draft intelligent responses—all while maintaining complete privacy.

### Why Camel?

- **Complete Privacy**: All processing happens locally on your Mac. Your emails never leave your device.
- **Multi-Account Management**: Manage multiple email accounts in isolated tabs with zero data mixing.
- **AI-Powered Intelligence**: Categorize, prioritize, and search through years of email history using semantic understanding.
- **Offline Operation**: After initial setup, works entirely offline—perfect for sensitive corporate environments.
- **Open Source**: Fully transparent, community-driven development with MIT license.

## Features

### 🔒 Privacy & Security
- **100% Local Processing**: No cloud services, no data transmission
- **Encrypted Storage**: SQLCipher encryption for all email data
- **Account Isolation**: Complete separation between email accounts
- **Zero Telemetry**: No usage tracking or analytics

### 📧 Email Management
- **Multi-Account Tabs**: Browser-like tabs for different email accounts
- **Smart Categorization**: AI-powered email categorization (Important, Action Required, Newsletters, etc.)
- **Gmail-Style Starring**: Star important emails for quick access
- **Bulk Import**: Import from Gmail (.mbox), Outlook (.pst/.ost), and standard .eml files
- **Live Processing**: Process forwarded emails as they arrive

### 🤖 AI Intelligence
- **Natural Language Search**: "Find all AWS support emails from last month"
- **Semantic Understanding**: Search by meaning, not just keywords
- **Smart Summaries**: AI-generated email summaries and insights
- **Response Drafting**: Generate contextual email responses
- **Chat Interface**: Conversational queries about your email history

### ⚡ Performance
- **Optimized for M1+**: Runs efficiently on M1 MacBook Air with 8GB RAM
- **Fast Processing**: 2-3 seconds per email
- **Quick Search**: 5-15 seconds for simple queries
- **Large Scale**: Handles 100K+ emails per account

## System Requirements

- macOS 12.0 (Monterey) or later
- Apple Silicon Mac (M1, M2, M3, M4) or Intel Mac with 8GB+ RAM
- 10GB free storage (4GB for AI model + email storage)
- Ollama installed for AI model management

## Installation

### Step 1: Install Ollama

```bash
# Install Ollama using Homebrew
brew install ollama

# Start Ollama service
ollama serve

# Pull the required AI model (one-time download, ~4GB)
ollama pull qwen2.5:7b
```

### Step 2: Download Camel

#### Option A: Download Pre-built Application
1. Download the latest release from [Releases](https://github.com/yourusername/camel/releases)
2. Move Camel.app to your Applications folder
3. Open Camel from Applications or Spotlight

#### Option B: Build from Source

```bash
# Clone the repository
git clone https://github.com/yourusername/camel.git
cd camel

# Build the application
swift build -c release

# Run the application
.build/release/CamelEmailAssistant
```

## Usage

### Getting Started

1. **Launch Camel**: Open the application from your Applications folder
2. **Create Account**: Click the "+" tab to add your first email account
3. **Import Emails**: 
   - Gmail: Export via [Google Takeout](https://takeout.google.com) as .mbox
   - Outlook: Export as .pst file
   - Individual: Drag and drop .eml files
4. **Wait for Processing**: AI will categorize and index your emails (15-20 emails/minute)
5. **Start Exploring**: Use natural language search or browse categorized emails

### Key Features

#### Multi-Account Management
- Each account appears as a separate tab
- Switch between accounts instantly
- Complete data isolation between accounts
- Unread badges show pending emails

#### Smart Search
```
Examples:
- "Show me all invoices from 2024"
- "Find emails I need to respond to"
- "Important emails from John about the AWS project"
- "Newsletters I haven't read"
```

#### Email Processing
- **Batch Import**: Process large email archives
- **Live Forwarding**: Set up email forwarding from your current provider
- **Manual Categorization**: Override AI decisions with your preferences
- **Bulk Operations**: Select multiple emails for actions

#### Response Generation
1. Select an email requiring response
2. Click "Generate Response"
3. Choose from multiple AI-generated options
4. Edit and refine as needed
5. Copy to clipboard for sending via your email client

## Privacy

Camel is designed with privacy as the top priority:

- **No Cloud Services**: All AI processing happens on your device
- **No Network Calls**: After model download, operates completely offline
- **No Data Collection**: Zero telemetry or usage analytics
- **Encrypted Storage**: All emails encrypted at rest with SQLCipher
- **Open Source**: Complete transparency in code and operations

## Development

### Prerequisites

- Xcode 14.0+
- Swift 5.7+
- macOS 12.0+ SDK
- Ollama installed and running

### Building from Source

```bash
# Clone repository
git clone https://github.com/yourusername/camel.git
cd camel

# Generate Xcode project
swift package generate-xcodeproj

# Open in Xcode
open CamelEmailAssistant.xcodeproj

# Or build from command line
swift build
swift test
swift run
```

### Project Structure

```
CamelEmailAssistant/
├── App/                    # Application entry points
├── Models/                 # Data models
├── Services/               # Business logic
├── Views/                  # SwiftUI views
├── Utilities/              # Helper functions
└── Resources/              # Assets and configs
```

### Running Tests

```bash
# Run all tests
swift test

# Run specific test
swift test --filter EmailParserTests

# Generate code coverage
swift test --enable-code-coverage
```

## Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

### How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to your branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Philosophy

- **Privacy First**: Never compromise user privacy
- **Local Processing**: Keep all operations on-device
- **Clean Code**: Follow Swift best practices
- **User Experience**: Maintain Notion-style minimal design
- **Performance**: Optimize for M1 MacBook Air baseline

## Roadmap

### Current Phase (v1.0)
- ✅ Multi-account email management
- ✅ Email import from major providers
- ✅ AI categorization and search
- ✅ Response generation
- ✅ Account isolation

### Future Plans (v2.0+)
- [ ] Direct email sending capability
- [ ] Real-time IMAP/POP3 sync
- [ ] Calendar integration
- [ ] iOS companion app
- [ ] Team collaboration features
- [ ] Plugin system for extensions

## Support

- **Documentation**: [Wiki](https://github.com/yourusername/camel/wiki)
- **Issues**: [GitHub Issues](https://github.com/yourusername/camel/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/camel/discussions)
- **Security**: Report security issues to security@camelapp.io

## License

Camel is released under the MIT License. See [LICENSE](LICENSE) file for details.

## Acknowledgments

- Built with [Ollama](https://ollama.ai) for local AI model management
- Powered by [Qwen 2.5](https://github.com/QwenLM/Qwen2.5) language model
- Inspired by privacy-focused email solutions
- Developed with assistance from Claude AI

---

<p align="center">
  Made with ❤️ for the privacy-conscious professional
</p>

<p align="center">
  <a href="https://camelapp.io">Website</a> •
  <a href="https://twitter.com/camelapp">Twitter</a> •
  <a href="https://discord.gg/camelapp">Discord</a>
</p>