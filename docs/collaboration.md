# Working together

Aditya and Nikita (GitHub `NikFury137`) both build TRCK and TRCK Gym. Nikita mostly owns integrations. Use cases are decided together. Either of us can change anything.

## Access (one time)
1. **GitHub.** Aditya: repo Settings, Collaborators, Add people, `NikFury137`, role Admin. Nikita accepts the email invite.
2. **Claude.** Nikita uses her own Claude account: connect GitHub at claude.ai/connect-github, then start a Claude Code session with `aditya1106sharma-pixel/trck` selected. The Claude GitHub App is already installed on this repo. On her own laptop, `git clone` and run `claude` in the folder.
3. **Supabase (gym).** Aditya: Supabase dashboard, Organization settings, Team, invite Nikita's email as Owner or Administrator. That covers the database, SQL editor, auth settings and Edge Functions.
4. **Supabase (TRCK sync).** Same, for the TRCK project, if she works on sync, `meal-photo` or `coach`.
5. **Google Cloud (sign in with Google).** Aditya: Google Cloud console, IAM, add Nikita as Editor on the project that holds the OAuth client.
6. **GitHub Pages variables.** Admins can see and edit them under Settings, Secrets and variables, Actions. Nothing extra to do.

Never paste a key, token or password into chat, an issue or a commit. Share it through the dashboard where it lives, or a password manager. `.env` files stay on your own machine.

## Day to day
- `main` is what is live. Never push to it directly. Work on a branch (`nikita/<topic>`, `aditya/<topic>`, or the `claude/...` branch a Claude session makes) and open a pull request.
- CI must be green: `npm test`, `npm run test:db`, `npm run build`, and the Playwright smoke tests.
- Either of us can review and merge. Run `/review` in Claude before asking. SQL changes also go past the `db-guard` agent.
- Keep a pull request to one thing. Write what to set up after merging (a migration, a variable) in the template.
- Pull `main` before starting, and merge `main` into your branch if it moved.

## Who decides
- Product: use cases and scope are agreed by both of us, written up with `/research` and `/prd`.
- Anything that costs money, needs a paid API key or adds a server: ask the other person first. Integrations can add free tiers, but say which limit we would hit first.
- Database: a column is never renamed or dropped. New ones are nullable, in a new migration file, with tests in `supabase/gym/test/rls.sql`.

## Integrations
Put each integration behind one file (as `gym/src/api.ts` is for Supabase), keep keys as Supabase function secrets or GitHub variables, never in the browser bundle unless they are meant to be public (like the Supabase anon key). Write a short `docs/<name>-setup.md` with the steps to turn it on and off.
