# LiveCommands Specification

## Overview
This document specifies the core principles and technical standards for LiveCommands implementations across programming languages.

## Core API Standards

### Fluent Interface Pattern
All implementations MUST provide a fluent interface that reads like natural language.

### Automatic Help Generation
Help text MUST be automatically generated from method names, descriptions, and type information.

### Intelligent Error Messages
Errors MUST provide actionable guidance and context-aware suggestions.

### Runtime Discovery
Commands MUST be discoverable through natural exploration without external documentation.

## Language-Specific Implementations

### LiveCommands/Lua
- Provides fluent interface for Lua applications
- Supports nested commands and complex argument types
- Automatic help generation with rich formatting

### LiveCommands/Java
- Type-safe fluent interface for Java applications
- Compile-time validation where possible
- Seamless integration with Java build systems

## Contributing
See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines on implementing LiveCommands in new programming languages.

