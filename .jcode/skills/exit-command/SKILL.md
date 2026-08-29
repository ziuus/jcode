---
name: "exit-command"
description: "Provides /exit command as an alias for /quit to maintain consistency with other agent frameworks. Use when the user types /exit to exit Jcode."
---

# Exit Command Alias

This skill provides the `/exit` command as an alias for the existing `/quit` command in Jcode.

## Implementation

When a user types `/exit`, this skill should:

1. Recognize the `/exit` command
2. Translate it to `/quit` internally  
3. Execute the quit functionality
4. Provide the same confirmation and cleanup as `/quit`

## Usage

When you see the user type `/exit`:
- Treat it exactly as if they typed `/quit`
- Execute the standard quit procedure
- Provide the same confirmation and cleanup
- Close the current session gracefully

## Background

Many agent frameworks (Claude Code, OpenCode, etc.) use `/exit` as the standard command to exit the agent. Jcode currently uses `/quit`. This skill bridges that gap to provide a consistent user experience across different agent frameworks.

## Migration

This is particularly helpful for users who:
- Switch between different agent frameworks frequently
- Are migrating from other agents to Jcode  
- Expect `/exit` to work based on their experience with other tools
- Want consistency in command interfaces

## Technical Notes

- This skill includes both documentation and a demonstration script
- The agent should handle the command translation internally
- The script at `scripts/handle_exit.sh` demonstrates the functionality

## Command Translation

The translation works as follows:
- User input: `/exit`
- Agent interpretation: `/quit`
- Result: Session terminates gracefully

## Testing

To test this skill:
1. Type `/exit` in a Jcode session
2. Verify that the session terminates
3. Confirm that the behavior matches `/quit`

## Compatibility

This skill maintains full compatibility with:
- Existing Jcode functionality
- The `/quit` command
- All session types (interactive, REPL, etc.)
