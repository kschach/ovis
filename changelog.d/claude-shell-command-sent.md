### Fixed
- A Chat message that starts with `!` runs in Claude Code's shell mode again. Its text stayed in Claude's
  input box without Enter, and the next message was refused because the box was not empty. **Send it** and
  **Take it back** work on such a message too.
