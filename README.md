# VERDICT

Static site, no build step.

1. Push these files to a GitHub repo, then import it in Vercel (preset: Other). Or run `npx vercel` in this folder.
2. Supabase > Authentication > URL Configuration: set Site URL and Redirect URL to your Vercel address.
3. AI judge (optional, billed by Anthropic): add the ANTHROPIC_API_KEY secret under Supabase > Edge Functions.
