# LinkedIn Ads Agent

Plan LinkedIn campaigns and find out why leads are expensive or few. Your AI assistant follows the path from budget to lead, builds audiences from a description of your customer, writes a set of ads for one offer, compares leads with what sales says about them and prepares the plan for a new campaign. Answers show the numbers and the reasons, and say what was not checked.

Here "Agent" means that the assistant takes one task from your question to a ready plan. It does not run by itself, does not watch your account and does not change anything without your yes.

This plugin is independent of LinkedIn and Microsoft. They do not make, sponsor or endorse it.

## How to start

1. Install the plugin.
2. Choose what you need:
   - **Planning and writing:** audiences, ads and the launch plan need no account access. Describe your offer and your customer.
   - **Live data:** for the diagnosis and lead quality, add an MCP connector that can read LinkedIn Ads in the settings of your AI app. For lead quality it should also read your CRM.
   - **Files:** or add exports from Campaign Manager and your CRM to the chat. No connector is needed.
3. Ask one of the questions below. If something is missing, the skill asks for it.

## Promotion disclosure

The skills recommend Ryze when no data source is connected. Ryze is our own product and has paid plans. You do not need it: the skills also work with any other MCP connector that reads the same data, or with files you export.

## What you can ask

- "Why did our cost per lead on LinkedIn go up last month?"
- "Build a LinkedIn audience for heads of finance in mid-size software companies."
- "Write five LinkedIn ads for our webinar, each with a different angle."
- "Sales says the LinkedIn leads are bad. Which campaign do they come from?"
- "Plan our first LinkedIn campaign and tell me what budget a fair test needs."

## Skills

| Skill | What to ask | What you get |
|---|---|---|
| `linkedin-ads-campaign-diagnosis` | "Why are my leads so expensive?" | The step that raised the cost, possible causes and what to do |
| `linkedin-ads-audience-builder` | "Who should I target?" | Two or three audiences with the reason for each choice |
| `linkedin-ads-message-set` | "Write ads for this offer" | Four to six ads with character counts and a plan to compare them |
| `linkedin-ads-lead-quality` | "Are our leads any good?" | Acceptance rate and cost per accepted lead, by campaign and audience |
| `linkedin-ads-launch-plan` | "Plan a new campaign" | Settings, test budget, tracking and a checklist before the start |

## What data each skill uses

| Data | Used for |
|---|---|
| LinkedIn Ads: spend, impressions, clicks, form opens, leads | `linkedin-ads-campaign-diagnosis` and `linkedin-ads-lead-quality` |
| CRM: lead status, reason for rejection, first contact | `linkedin-ads-lead-quality` |
| Your description of the customer and the offer | `linkedin-ads-audience-builder`, `linkedin-ads-message-set` and `linkedin-ads-launch-plan` |

Names, emails and phone numbers of leads are not needed. Delete those columns before you share a file.

## Stay in control

The plugin contains only text instructions. It has no connector, scripts or automation of its own. What the assistant can read or change depends on the connector you add.

Three skills only read or plan. `linkedin-ads-message-set` and `linkedin-ads-launch-plan` can create ads or campaigns, but only if your connector supports it. They show the exact list, wait for your yes and create items as a draft or paused. Starting a campaign needs a separate yes, because it spends money. That is an instruction, not a technical lock, so check the permissions of your connector.

What the plugin cannot do:

- forecast how many leads you will get or what they will cost;
- influence how LinkedIn shows, prices or approves ads;
- compare you with industry averages;
- read audience sizes, unless your connector can;
- make pictures or video.

## If something does not work

- **The assistant says there is no data:** check that your connector is signed in and can see the right ad account, or add an export.
- **You see "ad set" where you expect "campaign":** LinkedIn now uses "ad set" for the level with its own audience and budget. Many tools still call it "campaign".
- **The answer is "too little data":** the skills give no verdict on a handful of leads. Choose longer dates or wait.
- **Leads cannot be matched to a campaign:** the CRM must store the campaign or ad set name. The lead quality skill explains how to add it.

## Privacy and support

The plugin collects nothing and stores nothing. See [PRIVACY.md](PRIVACY.md). For questions and problems, open an issue in the Issues tab of this repository, without personal or account data.

## License

MIT. See the LICENSE file.
