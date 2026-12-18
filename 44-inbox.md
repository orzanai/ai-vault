# INBOX: let Claude's Gmail connector clear your 15 GB quota

From the reel: *"Every Claude plan, even Free, can now trash your Gmail."*

Your Google account gets 15 GB, and Gmail, Drive and Photos all share it. When it fills up, Gmail stops sending and receiving, and mail sent to you bounces back to the sender. Claude's official Gmail connector can search your mail and move it to Trash, and it's on every Claude plan. This page has the prompt I'd give it, the search operators that find the heavy mail, and the one permission setting I'd never change.

## 1. Before you start

- **Plan:** the Gmail connector works on Free, Pro, Max, Ultra, Team and Enterprise. On Team and Enterprise, an Owner or Primary Owner has to enable it first.
- **Connect it:** follow the setup steps in Claude's connector docs (claude.com/docs/connectors/google/gmail). I'm not repeating the clicks here because the UI changes.
- **Check where your space actually is.** Gmail, Drive and Photos share the 15 GB, and only files you own count. If most of it is Drive or Photos, cleaning Gmail won't fix it.

## 2. Set Trash to Manual first

Once connected, Claude searches and reads your mail without asking. Tools that make changes, like moving mail to Trash, start at **Needs approval** under **Tool permissions**.

There's also an **Auto** mode. In Auto, Claude can use a Needs approval tool without asking unless an automated check flags the action as risky, and the docs say that check can miss risky actions. So I'd keep it here:

```
Tool permissions → Manual
```

With Manual, you approve every change by hand. For a tool that trashes email in bulk, that's the setting that matters.

## 3. The prompt

Paste this into a Claude chat with the Gmail connector on:

```
Help me free up Gmail storage. Use the Gmail connector to search my mail with these queries, one at a time:

1. larger:10M older_than:1y
2. has:attachment larger:10M
3. category:promotions older_than:1y

For each query, list what you found grouped by sender, with the subject and date of each email. Don't move anything to Trash yet. Ask me which groups to trash, then trash only the ones I name, and wait for my approval on every move. Never mark anything as spam, and never send, reply to or forward anything.
```

The last three sentences are the important ones. The connector can also send, reply, forward, label and mark as spam, and a cleanup job needs none of that.

## 4. The search operators

These are Gmail's own operators, so you can test any of them in the Gmail search bar before you hand them to Claude.

| Operator | What it finds |
|---|---|
| `larger:10M` | Emails bigger than 10 MB |
| `size:1000000` | Emails bigger than the given size in bytes (here about 1 MB) |
| `older_than:1y` | Emails older than a year. Units are `d`, `m` or `y`, like `older_than:6m` |
| `has:attachment` | Emails with an attachment |
| `category:promotions` | Emails in the Promotions tab |

Combine them with a space, which Gmail reads as AND:

```
larger:10M older_than:1y
has:attachment larger:10M older_than:2y
category:promotions older_than:6m
size:5000000 older_than:1y
```

Start with the biggest size and the oldest age. You'll trash fewer emails and free more space per approval.

## 5. The catch: Trash still counts

This one surprised me. The connector docs describe moving email to Trash and say nothing about permanently deleting it. And items in Trash and Spam keep counting against your storage until they're permanently cleared. Gmail does that on its own for Trash after 30 days.

So after Claude finishes:

- If you can wait, the space comes back within 30 days.
- If your quota is full right now and mail is bouncing, open Gmail and permanently clear Trash yourself. Check Spam too, since it counts as well.
- Look through Trash before you clear it. That's your last chance to pull something back.

## 6. What the connector can and can't do

| Action | Can it? | Asks first? |
|---|---|---|
| Search and read email | Yes | No |
| Move email to Trash | Yes | Starts at Needs approval |
| Mark as spam, label | Yes | Starts at Needs approval |
| Draft, send, reply, forward | Yes | Starts at Needs approval |
| Permanently delete | Not described in the docs | – |
| Read attachments | Up to 12 MB each, with code execution and file creation on | – |

## 7. Why not just ignore it

When the 15 GB is full, you can't send or receive email in Gmail. After two years over quota, Google says it might delete content across Gmail, Drive and Photos. A 20-minute cleanup with approval on every move beats both.

## My verdict

Let Claude trash your Gmail, but approve every move. Keep Tool permissions on Manual, feed it size and age operators instead of asking it to "clean up", and clear Trash yourself if you need the space today.

## Sources

- Claude Help Center: Gmail connector (claude.com/docs/connectors/google/gmail), for what the connector can do, plans, Tool permissions, Auto and Manual modes, and attachment limits.
- Google Gmail Help, answer 7190: search operators you can use with Gmail.
- Google Help, answer 6374270: how Google storage works, the shared 15 GB, what happens when it's full, and Trash and Spam counting toward the limit.
- Google Gmail Help, answer 7401: deleting messages and the 30-day Trash rule.
