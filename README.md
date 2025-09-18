# iOS SwiftUI Template 📱

A production-ready iOS project template using modern SwiftUI patterns, comprehensive documentation, and testing strategies.

## 🚀 Quick Start

1. Click "Use this template" button above
2. Name your new repository
3. Clone your new repository
4. Open in Xcode and rename "ProjectName" to your app name
5. Start building!

## 📁 What's Included

### Project Structure
```
YourApp/
├── CLAUDE.md                     # AI pair programming instructions
├── docs/
│   ├── PRD.md                   # Product Requirements Document template
│   └── ROADMAP.md               # Development roadmap template
├── YourApp.xcodeproj/
├── YourAppTests/
├── YourAppUITests/
└── YourApp/
    ├── Models/                   # Data models (@Observable)
    │   └── CLAUDE.md
    ├── Views/                    # SwiftUI views
    │   └── CLAUDE.md
    ├── Services/                 # Business logic
    │   └── CLAUDE.md
    └── Utilities/                # Helpers & extensions
        └── CLAUDE.md
```

### Key Features

✅ **Modern SwiftUI Architecture** (No MVVM)
- `@Observable` macro for data models
- Natural SwiftUI state management
- Services for business logic
- Clean separation of concerns

✅ **Comprehensive Documentation**
- PRD template for product planning
- Roadmap template for development milestones
- Directory-specific guidelines
- AI pair programming ready (Claude, Cursor, etc.)

✅ **Testing Ready**
- Unit test structure
- Integration test setup
- UI test configuration
- TDD guidelines included

✅ **Best Practices**
- Swift 5.9+ features
- Async/await patterns
- Protocol-oriented design
- Dependency injection ready

## 🏗️ Architecture

```
View (SwiftUI) → @State/@Binding
       ↓
Model (@Observable)
       ↓
Service (Business Logic)
       ↓
External Systems (API/Database)
```

## 📝 Using the Templates

### After Creating Your Project

1. **Rename ProjectName**:
   ```bash
   # In Xcode, rename the project
   # Update folder names and imports
   ```

2. **Fill out PRD.md**:
   - Define your product vision
   - Identify target users
   - List core features
   - Set success metrics

3. **Plan with ROADMAP.md**:
   - Set version milestones
   - Prioritize features
   - Track technical debt

4. **Follow CLAUDE.md**:
   - Use for AI pair programming
   - Follow architectural guidelines
   - Maintain consistency

## 🛠️ Customization

### Adding Your App Logic

1. **Models**: Add your data models with `@Observable`
2. **Views**: Build your UI with SwiftUI components
3. **Services**: Implement business logic
4. **Utilities**: Add helpers and extensions

### Scaling the Structure

As your app grows:
```
Views/
├── Shared/           # Reusable components
├── Authentication/   # Login, SignUp, etc.
├── Dashboard/        # Main app screens
└── Settings/         # Preferences
```

## 🧪 Testing

The template encourages TDD:
1. Write tests first when possible
2. Use XCTest for unit tests
3. Implement integration tests
4. Add UI tests for critical flows

## 🤖 AI-Powered Development

This template is optimized for AI pair programming with:
- Claude (with Context7 MCP for up-to-date docs)
- GitHub Copilot
- Cursor
- Other AI assistants

The CLAUDE.md files provide context at every level for better AI assistance.

## 📚 Documentation

- **CLAUDE.md**: Architecture and development guidelines
- **docs/PRD.md**: Product requirements template
- **docs/ROADMAP.md**: Development roadmap template
- **Directory CLAUDE.md files**: Specific guidelines for each section

## 🔧 Requirements

- iOS 17.0+ (configurable)
- Xcode 15.0+
- Swift 5.9+

## 📄 License

This template is available under the MIT License. Use it freely for personal or commercial projects.

## 🙏 Acknowledgments

Built with insights from modern iOS development best practices and SwiftUI's natural patterns.

---

## Starting Your Project Checklist

- [ ] Use this template to create your repository
- [ ] Clone your new repository
- [ ] Rename ProjectName to your app name
- [ ] Update bundle identifier
- [ ] Fill out PRD.md with your product vision
- [ ] Plan v0.1 in ROADMAP.md
- [ ] Create initial models
- [ ] Build first view
- [ ] Add first service
- [ ] Write first test
- [ ] Commit and push
- [ ] Start iterating!

---

*Happy coding! 🎉 May your app be bug-free and your reviews five-star!*