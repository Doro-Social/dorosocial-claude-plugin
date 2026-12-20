# Doro Social for Claude

Manage your social media calendar from Claude. Turn one idea into platform-specific drafts, check what is scheduled, and preview Instagram and Facebook comment-to-DM automations before they reach customers.

[Doro Social](https://doro.social) supports YouTube, TikTok, Instagram, LinkedIn, Facebook, Threads, X, and Bluesky. Available actions depend on your plan, the connected channel, and the permissions you grant.

## Connect your brands

1. Open the Doro Social plugin in Claude. Under **Connectors**, select **Doro Social** and choose **Connect** if prompted.
2. Sign in to Doro Social, choose the brands Claude may access, and review the permissions.
3. Ask Claude, “Which brands did I authorize? Show the next seven days of scheduled posts for one brand I choose. Make no changes.”

For manual MCP setup, use `https://doro.social/mcp/claude` and follow the [connection guide](https://doro.social/help/connect-ai-agent-mcp). You can revoke access in Doro Social under **Settings → Agent connections**.

## Try a workflow

| Goal | Ask Claude |
| --- | --- |
| Fill a gap in your calendar | “Find the next weekday with no posts. Suggest a time in my time zone and wait for my approval.” |
| Adapt a launch for two audiences | “Use my latest unused image and saved brand voice. Write a short Instagram caption and a LinkedIn post that explains the customer problem. Save both as unscheduled drafts.” |
| Check a post before scheduling | “Preview my LinkedIn draft. Check whether the media and copy are ready, then show me what needs fixing.” |
| Test DM automation | “Show my Instagram rules. Let me pick one, then preview comments that say ‘guide’ and ‘thanks’. Show which would trigger a DM without sending one.” |
| Review results | “Show available YouTube performance metrics for my recent posts. Flag any missing data.” |

Scheduling requires review by default. A brand owner can enable automatic scheduling for a specific connection. Immediate publishing and retries require approval. DM previews require an eligible Instagram or Facebook account and an existing rule. A preview does not send a message.

## How AI features use your content

When you request AI-generated posts, Doro Social sends the selected transcript and writing instructions to OpenAI. An AI model run by OpenAI writes the drafts and returns them to Doro Social for your review. Generating drafts does not publish them.

If you request transcription, a speech recognition model converts the selected audio to text. Doro Social supports direct processing by OpenAI and, where enabled, routing through OpenRouter to the selected model provider.

These optional features require account access and may use credits. For text generation, ask Claude for the estimated cost before you proceed.

## Access and privacy

The plugin includes a workflow skill and a connection to Doro Social’s hosted MCP server. Claude sends the details needed for your request, such as a brand, caption, or scheduled time. The server returns information within your granted permissions and records agent activity as described in the [privacy policy](https://doro.social/privacy).

If a post count is unavailable, check that you selected the right brand and granted permission to read posts. An unreadable calendar can’t tell you whether the schedule is empty.

[MCP documentation](https://doro.social/developers/mcp) · [Help center](https://doro.social/help) · [Contact support](mailto:support@doro.social)

The [MIT license](LICENSE) covers the files in this plugin bundle. Doro Social accounts and the hosted service are governed by the [Doro Social terms](https://doro.social/terms).
