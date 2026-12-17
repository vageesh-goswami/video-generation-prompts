# Guide for agents

This repository collects short, copy-ready AI video prompts. The public catalog
lives in [README.md](README.md). These instructions apply to the whole repository.

## Write a prompt

1. Read the user's brief and preserve any requested subject, style, duration,
   aspect ratio and camera direction. For a standalone prompt request, return
   the prompt in chat. Edit the catalog when the user asks to add or update entries.
2. Start with a visible opening frame. Name the subject, its position and the
   setting. For image-to-video, use the reference as the opening frame and
   focus on what changes.
3. Describe one main action in a continuous shot. Give the camera one clear
   direction, such as a slow push forward or a fixed overhead view. Choose a
   lighting or texture detail that helps the viewer see the action.
4. Specify what the viewer sees at the end. For a loop, explain how the subject,
   camera and background return to their starting positions.
5. Read the prompt on its own. Replace vague directions such as “make it
   cinematic” with observable details such as “passing headlights sweep across
   the wet brick wall.” Keep the language usable across video generators unless
   the user names a specific tool.

## Add a catalog entry

Choose the closest section in the README. Use its suggested framing and a
duration of 5–8 seconds when the brief leaves those choices open. Give the
shot a distinct title and follow this Markdown format.

````markdown
### First frost

**6 seconds · 16:9**

```text
Frame a single red leaf on a frost-covered railing at sunrise. Keep the camera
still as a breeze lifts the leaf and carries it out of frame to the right.
Low sunlight catches the ice crystals. Hold for one second on the dark leaf
outline left in the frost.
```
````

For a looping shot, append ` · Loop` inside the bold settings line. Keep the
prompt block self-contained and free of placeholders. The “Make your own”
template is the place for fill-in fields.

Update the opening count and the shot titles in the browse table whenever
entries change. If you add or rename a section, update its table link too.

## Check the change

- Count the `###` shot headings in the README. Exclude the reusable template.
- Check that each shot appears once in the table, each section link resolves,
  and each prompt has a duration, aspect ratio and closed `text` fence.
- Read the action in sequence. Check that the timing fits, the camera directions
  agree and important details stay consistent between the first and last frames.
- Review `git diff` and run `git diff --check`. For staged edits, use
  `git diff --cached` and `git diff --cached --check`.
- Report what you checked. Only describe a prompt as tested in a video generator
  if you generated and reviewed the clip.
