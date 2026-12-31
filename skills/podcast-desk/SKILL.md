---
name: podcast-desk
description: Opens the Podcast Desk, a live page of the user's podcast from PodcastAI with a release checklist, Shorts to compare and plan, a calendar of episodes and posts, download charts, a searchable transcript, quote cards and episode covers to save as pictures, a sound editor and a script timer. Use when the user wants to see, open or show their podcast, a dashboard, a content calendar, charts, a quote card, a cover or a teleprompter, or to work on a page instead of in the chat. For one fact or one change, use the tools and answer in the chat.
---

# Podcast Desk

The page is finished: `assets/desk.html`, beside this file. Make it as it is. Don't rewrite, shorten or restyle it, and don't read it through first.

If there are no PodcastAI tools here, PodcastAI isn't connected. Ask the user to connect it and sign in, then stop: https://podcastai.com/docs/help/mcp/connect

## 1. Open the One They Have

If you can list the user's artifacts, look for one named "Podcast Desk". If they have one, give them that link and stop. It is live, so it is never out of date. Make another only if they ask, or if theirs doesn't work.

## 2. Make It

1. Make an artifact named "Podcast Desk" from the file itself. If your tool takes a file's path, give it the path. If it takes only text, copy the file whole.
2. Let the page read PodcastAI. Give it the current runtime contract version, and declare these capabilities:
   - `mcp`, with one server. Its name is the PodcastAI connection's name exactly as this app shows it, usually `PodcastAI`. Its tools are `list_shows`, `list_episodes`, `get_episode`, `show_episode`, `list_clips`, `get_clip_posts`, `get_clip_plans`, `get_episode_transcript`, `get_show_analytics` and `plan_clip_posts`. Add no others.
   - `downloads`, so a picture or a recording can be saved.
   - `sample`, so its Ask Claude buttons can answer on the page.
3. Put none of the user's data in it. The page reads it live, for whoever opens it, from their own connection.
4. Tell the user in one or two sentences: the page is ready, and Claude will ask once if it may read PodcastAI. Name the tab that answers what they asked.

| They want | Tab |
| --- | --- |
| What needs doing, what is next | Today |
| What an episode still needs before release | Episodes |
| To compare, choose or plan Shorts | Shorts |
| What goes out when | Calendar |
| Downloads, countries and apps | Numbers |
| To find a quote, or pick a moment for a new Short | Transcript |
| To cut, clean up or shorten a recording, add music, or make a trailer | Edit |
| A quote card or an episode cover | Pictures |
| To time or read out a script | Script |

## 3. If a Page Can't Read PodcastAI Here

Some apps can show a page but can't let it use a connection. Then save the answers in the page:

1. Call the tools the user's question needs. Always include `list_shows` with no arguments, and `list_episodes` with the show's handle and `per_page` 50. For Numbers add `get_show_analytics`. For one episode add `get_episode`, `show_episode`, `list_clips` and `get_episode_transcript`.
2. In a copy of the file, fill the block `<script id="saved">` with JSON. Change nothing else.

```json
{"lang": "en", "view": "numbers", "show": "the show's handle", "episode": "the episode's handle", "saved_at": "the time now, such as 2027-01-15T14:00:00Z",
 "answers": [{"tool": "list_shows", "args": {}, "answer": {}}, {"tool": "get_show_analytics", "args": {"show": "the show's handle"}, "answer": {}}]}
```

- `view` is today, episodes, shorts, calendar, numbers, edit, transcript, card or script.
- `args` are the arguments you called the tool with, always with handles, not titles. `answer` is the tool's whole answer, unchanged.
- Write each `<` inside the JSON as `\u003c`.

Say that this copy shows PodcastAI as it was at that time. Anyone the user shares it with can read what is in it.

If this app can't show pages at all, say so in a few words and answer in the chat. For one episode, `show_episode` shows a card where the app can.

## 4. What the Page Does

- It changes nothing in PodcastAI. Make the Plan makes a plan of posts, and the user still presses Schedule in PodcastAI.
- Its Ask Claude buttons answer on the page: what to do next, what to cut, a trailer, quotes, new Shorts, the words of a post, a shorter script. Claude asks the user once if the page may do this. It uses their own Claude plan, not their PodcastAI AI allowance. Where an app can't do it, the same buttons copy the request.
- Its Copy buttons copy a request for the user to paste here. Treat a pasted one like any other request, with the same checks before anything is posted, published or saved.
- A cover made on the page is type, color and shapes, not a drawing or a photo. The user saves it, then adds it to the episode in PodcastAI. There is no tool here that adds it for them.
- "Make a Short of ... from 1:54 to 2:28" comes from the transcript. Use the `pick-and-trim-shorts` skill for it.
- Edit works on a file the user chooses from their own device. It stays in their browser and PodcastAI isn't changed. For how to help with it, use the `edit-a-recording` skill.
- Words typed in the page stay in the page. Nothing is saved in PodcastAI until the user asks you to.
- If the page says to connect or sign in again, that is about the user's own connection. Tell them where: Settings, then Connectors.
