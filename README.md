# Songwriter Tool Kit

A Claude plugin that helps you write your own original songs. It's made for people who are just starting out.

Version 0.30 (beta). Created by Christopher Rowe.

![The Songs page, with buttons to keep writing or start a new song](docs/songs.png)

You bring the story. The kit walks you through it one step at a time, and Claude asks questions when you get stuck. When you're done you have a finished song with chords that you can print.

## Install

There's nothing to download. Claude gets the plugin straight from this page.

**In the Claude app:**

1. Open **Customize**, then **Plugins**.
2. Press **Add**, then **Add marketplace**.
3. Type `MusicalMiestro/songwriter-toolkit` and add it.
4. Find **songwriter-tool-kit** in the list and install it.

**In Claude Code:** run these two lines.

```
/plugin marketplace add MusicalMiestro/songwriter-toolkit
/plugin install songwriter-tool-kit@songwriter-toolkit-marketplace
```

Then type **/songtoolkit** in any chat. The first time, Claude makes your own private copy of the kit and opens it. After that, the same command brings you back to your songs.

Claude may ask for permission the first time you save a song or use a Claude button. Say yes, or those parts won't work.

## Write your first song

1. On the **Songs** page, press **Start a new song**. The Guide opens.
2. Say what the song is about. One small moment works better than a big idea.
3. Give it a title.
4. Make your plan. Pick a section and press Add, in any order you like, or type your own section name. Each one goes on the lyric sheet in [square brackets], so you can see where the words go. There are ready-made plans too. You can have as many as you need, and each one can have its own words.
5. Write the chorus, then the other sections. Each step has a short lesson and an example.
6. Press **Arrange the lyric sheet** and read it out loud.
7. Pick some chords, then save a page to print.

Not sure where to click? Press **Show me how** and the kit walks you through it, one step at a time. Stuck on a step? Press **Ask me questions**. Your answers can turn into lines.

![The guide on the verse 1 step, next to the lyric sheet](docs/guide.png)

There's also a finished example song called "Porch Light" that you can look through.

## What's in it

**Songs** keeps everything you write. It saves by itself and keeps older versions, so you can go back.

**Write** has your lyric sheet on one side and the tools on the other:

| Tool | What it does |
|---|---|
| Guide | Walks you through a whole song, with a plan you can change |
| Chat | Claude can see your song, and asks questions before it offers lines |
| Ideas | Things to try when the page is empty |
| Rhymes | Perfect and near rhymes, plus any slang you add |
| Chords | Use any chords you want, with guitar and piano pictures, or start with a ready-made set |
| Chord sheet | Drag chords to any spot above your lyrics, shown as letters, music symbols or chord pictures, with strum marks, and play the song's chords on guitar, piano, organ or strings while you sing along |
| Build backwards | Pick the last line first, then write up to it |
| Suggestor | Notes on your song, or small changes you can take or leave |

**Check and print** counts syllables, points out worn-out phrases, and makes a clean page with the chords over the words.

**Help** has 15 step-by-step guides. Press **Walk me through it** and the kit points at each button as you go. It also has short lessons on how songs work.

![Step-by-step help pointing at the play button](docs/help.png)

![The chord helper with guitar chord pictures](docs/chords.png)

![Dragging a chord over a line on the chord sheet](docs/chordsheet.png)

![A finished song with chords over the words](docs/print.png)

## Things you can ask Claude

These work in any chat, even without the kit open:

- "Help me write a song about my grandpa's truck."
- "Give me notes on these lyrics, but don't rewrite them."
- "What should happen in my second verse?"
- "Build my rhyme dictionary for the Songwriter Tool Kit."

## Good to know

- **Your songs are private.** They save to your own Claude account. Nobody else can see them unless you share your page.
- **Some buttons use your Claude usage.** That's Chat, Ideas, Build backwards, the Suggestor and the help buttons in the Guide. Rhymes, chords, checks and saving don't.
- **It doesn't record or sing.** It can play your chords in time so you can sing along, and that's it.
- **Making songs with Suno?** Use the [Suno Song Kit](https://github.com/MusicalMiestro/Suno-Song-Kit). You can have both installed.

## If something goes wrong

| Problem | Try this |
|---|---|
| A Claude button doesn't work | Open the kit inside Claude, not from a downloaded file. If it still fails, reload the page and say yes when it asks for permission. |
| There aren't many rhymes | You're on the 5,000-word starter list. Ask Claude to "build my rhyme dictionary for the Songwriter Tool Kit" to get 50,000. |
| You lost some words | Look under **Versions** on the Songs tab. |
| A song isn't on your other device | Press **Refresh** on the Songs tab. |
| The printed page doesn't pop up | Open the file the kit saved, then print it from your browser. |

Found a bug? [Open an issue](https://github.com/MusicalMiestro/songwriter-toolkit/issues) and say what you clicked and what happened.

## Updating

In the Claude app, go to **Customize**, then **Plugins**, and press **Check for updates** on the marketplace you added. In Claude Code, run `claude plugin update songwriter-tool-kit@songwriter-toolkit-marketplace` in your terminal. Then start a new chat and type **/songtoolkit**. Claude will offer to update your copy. Your songs stay where they are.

Don't delete your copy of the kit to update it. Your songs are stored with it. See the [changelog](CHANGELOG.md) for what's different in each version.

## Credits and license

Rhymes come from the [CMU Pronouncing Dictionary](http://www.speech.cs.cmu.edu/cgi-bin/cmudict), and the word order comes from [wordfreq](https://github.com/rspeer/wordfreq). Some of the lyric lessons lean on Pat Pattison's work on songwriting.

Free to use and change under the [GPL-3.0 license](LICENSE).
