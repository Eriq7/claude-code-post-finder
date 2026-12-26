---
name: post-finder
description: Finds what's worth posting from the user's own work (notes, skills, projects) since the last run, shows each topic in two lines, writes only the ones the user says yes to, and lines them up for each platform's built-in scheduler. Only use when the user types /post-finder.
argument-hint: "[optional: a folder or topic to look at]"
disable-model-invocation: true
---

# post-finder

The user makes and learns a lot, but doesn't want to spend hours working out what to post. Your job is to go through what they did since last time, find the few things worth sharing, and only write the ones they pick.

Two things matter more than anything else here:
- **They pick before you write.** Never write drafts for topics they haven't said yes to. When this skill wrote first and asked later, 12 out of 14 drafts were thrown away.
- **Everything comes from things they really did.** Opinions, reasons and experiences can only be theirs. Don't make any up.

## The queue file

Everything this skill needs to remember is in one file, `post-queue.md`. Look for it in the current folder only. If it isn't there, don't search the rest of the computer. Ask the user in one message: where it is if they already have one, or else the settings below and which folder to create it in.

```markdown
# Post queue

Last searched: never

## Settings
- Folders to search: <notes, skills, projects>
- Topics I post about: <for example: AI>
- Platforms and languages: <for example: X in English and Chinese>
- Never touch: <for example: my job, family, health, money, addresses>
- Posting time and gap: <for example: 9 pm, one every 2 days>

## Topics I said no to

## Drafts not scheduled yet
```

"Never touch" is a hard line. If you aren't sure whether something can be public, don't write it. Ask in one line.

## 1. Check the last batch

If earlier posts were scheduled and the date has passed, ask the user whether they went out. If the platform didn't allow a link when scheduling, remind them to add it now.

## 2. Search

Start from "Last searched". For each folder in Settings, list what's new. If the folder is a git repo:

```bash
cd "<folder>"; SINCE=2026-01-31
BASE=$(git log --before="$SINCE 00:00" -1 --format=%h)
[ -n "$BASE" ] || BASE=$(git hash-object -t tree /dev/null)   # repo is newer than the date: compare with nothing
git -c core.quotepath=false diff --numstat "$BASE" -- . | sort -rn | head -50
git -c core.quotepath=false status --porcelain | grep '^??'
git log --since="$SINCE 00:00" --format='%ad | %s' --date=short
```

If it isn't:

```bash
find "<folder>" -type f -newermt "2026-01-31" -not -path '*/node_modules/*' -not -path '*/.git/*'
```

If "Last searched" is "never", read through all of the folders once.

Drop anything on the "Never touch" list by file name before you open it. Then read what's new. Renames, moved files and formatting changes don't count as new.

A topic has to pass all of these:
- It's one of the topics the user posts about.
- They made it, tried it, or got burned by it themselves. It isn't something copied from elsewhere.
- Someone else can use it, or will understand something new.
- It hasn't been posted, and it isn't under "Topics I said no to".

Not sure if it passes? Leave it out. One or two good topics beat ten weak ones. If nothing passes, say so and stop. Don't fill the gap.

## 3. Let the user pick

Show each topic like this, and nothing more:

- One line: number and title.
- Exactly two bullets on what the post is about. Someone who knows nothing about it should get it. Explain any term in a few plain words.

No drafts, no pictures, no dates yet. Wait for the user.

Once they've picked, write it down right away:
- Topics they didn't want go under "Topics I said no to", so they never see them again.
- "Last searched" becomes the day you searched.

## 4. Write the ones they picked

Before writing, look for the user's own words on why they made it: in the files, commit messages and notes. If you can't find any, ask. One question per post at most.

How to write it:
- **First line**: what the reader gets, or the problem they'll recognize. No warm-up.
- **Middle**: the problem, what they tried first, why that wasn't enough, what works now.
- **End**: one question people will want to answer.
- Keep it short. Use words the user uses. Spoken language, short sentences, no buzzwords, no em dashes.
- If a platform has a length limit, count with a script. On X, a free account gets 280 per post, a Chinese character counts as 2, and any link counts as 23. Too long means a thread where every post makes sense alone.
- **Picture**: one per post, and it has to make the point at a glance. A real screenshot beats a drawing: dark background, cropped to one or two short lines, one red box around the key part. Fewer words is better. A classic painting or a real photo also works. No cartoons or clip art.
- If there's a link, put it in the last post of the thread or in the first comment.

Save the full drafts in the queue file. In the chat, show the full text in one language and for one platform only. The other versions say the same thing, so don't make the user read it all twice. Mark every sentence you added yourself, so they can check it's true.

## 5. Schedule

Only after the user says yes to the text. Suggest a date for each post from the gap in Settings.

Use each platform's own scheduler. Give the user the final text, the picture and the time for each post, ready to paste. Don't click through the website for them with a script: some platforms ban that, and X is one of them (https://help.x.com/en/rules-and-policies/x-automation). If they want it fully hands-off, the official API is the safe way.

## 6. Clean up

When a post is scheduled, delete its draft from the queue file. The platform is holding it now.
