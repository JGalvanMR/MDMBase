# MDM System Context

## Architecture
- Android client (Kotlin)
- WebSocket communication
- Command-based system using handlers

## Command Flow
1. Backend sends command
2. Device receives via WebSocket
3. Handler executes action
4. Device responds with status

## Rules
- Each command must be independent
- Handlers must be reusable
- Always validate inputs

## Notes
- System must support scalability
- Avoid tight coupling