# Retcon 

Retcon is a memory system that provides a portable context layer for AI assistants.  It stores high-value, model-portable context so different models can operate with consistent knowledge about the user, past work, and prior decisions.

## How to use
1. Clone this repo.
2. Copy `profile-template.org` to `profile.org` with stable information you want every agent to know about you.
3. When you want to capture project state, upload `profile.org` to your chat session, and ask for a topic file.
4. Save the topic files under /topics in this repo, and commit it.

Most people will want to use markdown instead. Org files are plain-text, just find and replace `*` with `#`.
