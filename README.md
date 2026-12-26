# /post-finder

A Claude Code skill for people who want to post more but don't want to spend much time on it. AI goes through what you made since last time, finds what's worth posting, and writes only the ones you pick.

![What do I post today? All set.](images/ready.png)

## Why I made it

I used to post one by one. I'd think of something, write it for one app, then write it again for the other. It took a lot of time, and I forgot to share most of what I made.

At first I let AI pick and write by itself. It wrote 14 posts in one go and I kept 2. So now it has to ask me before it writes.

## What it does

1. **Search.** It goes through your notes, skills and projects, and looks only at what's new since last time.
2. **Pick.** Each topic comes with two short lines. You say yes or no. Topics you said no to never come back.
3. **Write.** It writes only the ones you picked, using your own words on why you made it. If it can't find them, it asks. It can't make them up.
4. **Schedule.** You read the draft. If it's good, you get the text, the picture and a date for each post, ready for the platform's own scheduler. Then it goes out on its own.

A topic has to pass all of these. If nothing passes, it says so and stops.

- It's about something you post about
- You made it or tried it yourself
- Other people can use it
- You haven't posted it, or said no to it before

## Install

```bash
git clone https://github.com/Eriq7/claude-code-post-finder.git
mkdir -p ~/.claude/skills
cp -R claude-code-post-finder/post-finder ~/.claude/skills/
```

## Use

Type `/post-finder`. The first time, it asks which folders to search, what you post about, and what it must never touch. It keeps all of that in one file, `post-queue.md`. Run it from the folder that file is in.

It only runs when you type it (it's set with `disable-model-invocation: true`).

It doesn't click through X or any other site for you. X doesn't allow scripts to do that ([X automation rules](https://help.x.com/en/rules-and-policies/x-automation)), so you paste the post into the scheduler yourself.

## 中文版

想做自媒体，又不想花太多时间的话可以试试。中文版在 [zh/post-finder/](zh/post-finder/)，安装方法一样，换成复制这个文件夹就行。
