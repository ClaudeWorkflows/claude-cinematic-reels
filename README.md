<p align="center">
  <a href="https://www.youtube.com/@claudeworkflows"><img src="images/hero.png" alt="One sentence in, one premium reel out. A free skill for Claude by claudeworkflows." width="100%"></a>
</p>

<p align="center">
  <a href="https://github.com/ClaudeWorkflows/claude-cinematic-reels/raw/main/reel-maker.zip"><img src="images/button-download.png" alt="Download the skill" height="52"></a>
  &nbsp;
  <a href="https://youtu.be/3ELRISn7FUk"><img src="images/button-youtube.png" alt="Watch on YouTube" height="52"></a>
</p>

<h1 align="center">Cinematic reels, made by Claude</h1>

<p align="center">
Write one sentence. Claude plans the scenes, finds real photos, cuts them out,<br>
adds the music and the sounds, and gives you a finished vertical video.
</p>

<p align="center">
  <a href="#see-what-it-makes">Demos</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#set-it-up-once">Setup</a> ·
  <a href="#make-your-first-reel">First reel</a> ·
  <a href="reel-maker/PROMPTS.md">All prompts</a> ·
  <a href="https://youtu.be/3ELRISn7FUk">Watch the video</a> ·
  <a href="https://www.youtube.com/@claudeworkflows">YouTube channel</a>
</p>

## See what it makes

All six reels were made with this workflow. **Press play and turn the sound on.**

<table>
  <tr>
    <td width="33%"><a href="https://github.com/user-attachments/assets/6cd3b61b-44be-4f69-985d-bbe19dfe67b3"><img src="images/coffee.webp" alt="Coffee reel" width="100%"></a></td>
    <td width="33%"><a href="https://github.com/user-attachments/assets/add720ea-e8fd-4302-bd41-5cdab8002f25"><img src="images/briefing.webp" alt="Briefing reel" width="100%"></a></td>
    <td width="33%"><a href="https://github.com/user-attachments/assets/96d420a0-e95a-4da2-8480-48b72b6f7707"><img src="images/one-thing.webp" alt="Focus reel" width="100%"></a></td>
  </tr>
  <tr>
    <td align="center"><b>Fresh coffee</b></td>
    <td align="center"><b>Stop asking, start briefing</b></td>
    <td align="center"><b>One thing at a time</b></td>
  </tr>
  <tr>
    <td><a href="https://github.com/user-attachments/assets/6c700c1e-8226-404b-94c4-94dd081bd76c"><img src="images/usage.webp" alt="Usage reel" width="100%"></a></td>
    <td><a href="https://github.com/user-attachments/assets/90a706f5-dcce-40f2-ba66-6d400c00ba0b"><img src="images/first-draft.webp" alt="First draft reel" width="100%"></a></td>
    <td><a href="https://github.com/user-attachments/assets/929ffe28-75ee-4cba-8cac-b9b8e09bd1b0"><img src="images/habit.webp" alt="Prompting habit reel" width="100%"></a></td>
  </tr>
  <tr>
    <td align="center"><b>Where your usage goes</b></td>
    <td align="center"><b>Never take the first draft</b></td>
    <td align="center"><b>The prompting habit</b></td>
  </tr>
</table>

## How it works

<p align="center"><img src="images/how-it-works.png" alt="One sentence, the plan, photos and music, your voice, the finished reel" width="100%"></p>

Claude stops twice and waits for your yes: once for the plan, and once for the still pictures. Everything else happens on its own.

<p align="center">
  <a href="https://youtu.be/3ELRISn7FUk"><img src="images/youtube.png" alt="Watch how it works on the Claude Workflows YouTube channel" width="100%"></a>
</p>

## Set it up once

It works in the normal [Claude app](https://claude.ai), in your browser or on your computer. You need a paid Claude plan.

**1. Add the skill**<br>
[Download reel-maker.zip](https://github.com/ClaudeWorkflows/claude-cinematic-reels/raw/main/reel-maker.zip) and keep it zipped. In Claude, open **Plugins**, click **Add**, choose **Upload plugin**, and pick the file.

**2. Connect the photos**<br>
Open [Unsplash for Claude](https://claude.com/marketplace/plugins/unsplash) and click **Add to Claude**. It's free.

**3. Connect the music (optional)**<br>
With an [Epidemic Sound](https://www.epidemicsound.com/tools/mcp/) plan, Claude finds the track for you. Without one, drop your own song into the chat.

**4. Allow the downloads**<br>
In **Settings → Capabilities**, turn on **Use the internet while making files**. Under **Allowed websites**, add these two:

```
images.unsplash.com
audiocdn.epidemicsound.com
```

## Make your first reel

Open a new chat, pick **Claude Opus 5.6**, and write:

```
Make me a reel about fresh coffee.
```

Then change the topic to yours. Want to run a step yourself? Every prompt is in **[PROMPTS.md](reel-maker/PROMPTS.md)**.

## Get a better result

| Do this | Why |
|---|---|
| Use the two stops | They are where your own taste comes in |
| Say what you see, and where | "The clock covers the letter t" works better than "make it better" |
| Ask Claude to keep everything else the same | Only the problem changes |
| Record in a quiet room | Each word appears at the moment you say it |

<details>
<summary><b>Questions people ask</b></summary>
<br>

**Why is the first reel slower?** Claude sets up its tools first.

**Can I use any music?** Use music you have the rights to.

**Which language can I speak?** The word timing works with English recordings.

**Can I use Claude Code instead?** Yes. Put the `reel-maker` folder into your project and write: `Install the skill in the reel-maker folder and check what my computer still needs.` It needs Python 3.10 to 3.13 and Node.

</details>

## Made by Claude Workflows

New Claude workflows every week, shown step by step. If this skill saved you time, subscribe and star this page so more people find it.

<p>
  <a href="https://www.youtube.com/@claudeworkflows?sub_confirmation=1"><b>▶ Subscribe to Claude Workflows on YouTube</b></a>
</p>

Made a reel with it? Tell me about it in the comments there. I'd love to see it.

<sub>Free to use, change and share under the <a href="LICENSE">MIT License</a>. The fonts have <a href="reel-maker/engine/fonts/LICENSE.txt">their own free license</a>.</sub>
