# Webling API Agent Skill

A comprehensive agent skill that provides complete guidance for interacting with the [Webling](https://webling.ch) API, an association membership management and accounting software.

**⚠️ Beta Status**: This project is provided as-is without any warranty. Some basic testing was done and proved that the skill works but mistakes WILL be made by the agent. Human validation and thorough testing of generated code is required.

**Disclaimer**: This is an independent project and is not affiliated with, endorsed by, or officially connected to Webling or webling.ch in any way.

## What It Does

This skill enables the agent to understand and work with Webling's complete API, including:
#### Fairly Tested :
- **Member Management**: Members, groups, forms, attendance tracking
- **Finance & Accounting**: Invoices, entries, accounts, periods, cost centers
#### Lightly tested :
- **Documents**: File management and folders
- **Articles**: Inventory and material management
- **Other Features**: Query language, replication/sync, data model navigation
#### Untested or tests failed :
- **Administration**: Users, roles, API keys

## Installation

There are two ways to use this skill:

1. **Use a release**: download the latest `.skill` file from [Releases](https://github.com/utorque/webling-api-claude-skill/releases) and install it through your agent's skill interface.
2. **Clone directly**: clone this repository and point your agent at the [`/skill`](./skill) folder (or copy it into your agent's skills directory).

## Usage

Once installed, the skill automatically activates when you work with Webling API operations. Simply ask your agent to help with Webling tasks. Here are two tested examples :
```
"Create a webling api call using python and requests to get a dataframe of all members and their detail."
"Do one to get all bookkeeping entries as a dataframe with columns "Date", "Debit Account", "Credit Account", "Value", "Text"."
```

## Development Tip

When testing generated code, use one of Webling's demo instances instead of a production account:

- **Demo environment**: <https://demo.webling.ch/admin> — sign in with `demo@webling.ch` / `webling`, then create an API key.
- **Demo reset**: the demo resets nightly, including API keys, so expect to recreate your key from time to time.
- **API reference**: <https://demo.webling.ch/api> is Webling's source documentation and the authoritative reference for double-checking this skill whenever something looks unclear or out of date.

## What's Included

- Complete endpoint documentation (50+ object types)
- Query language reference with examples
- Data model visualization showing all relationships
- Best practices for API usage and rate limiting
- Real-world usage patterns and workflows

## Contributing

Contributions, bug reports, and feedback are welcome. Please test thoroughly before submitting.

## License

MIT License - See [LICENSE](LICENSE) for details
