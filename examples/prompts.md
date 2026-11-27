# Example prompts for the Pipedrive MCP server

These work as written in Claude, ChatGPT, Cursor, Codex, Gemini CLI and the other clients listed in the README. Anything that changes the account comes back as an approval first.

## Read and report

- With Sprites, which campaigns produced won deals in Pipedrive this quarter?
- Ask Sprites how many Pipedrive deals were won last month by lead source, next to our ad spend.

## Change, create and launch

- Use Sprites to add the 40 webinar sign-ups in this CSV to Pipedrive as persons.
- Have Sprites move the Acme renewal deal to Negotiation and set the expected close date to the 15th.

## Recurring

- Every Monday, have Sprites summarize open Pipedrive deals by stage and owner.

## Tips

- Name the campaign, ad set or page in full. Sprites receives only the request, not the earlier chat.
- Say the period ("last 30 days", "this quarter"); your client passes today's date so it resolves correctly.
- Working on several businesses? Say "switch to <business name>" first (`choose_business`).
- To compare channels, ask about them in one request, for example "compare Google and Meta CPA last month".
