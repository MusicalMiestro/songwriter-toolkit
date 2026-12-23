---
name: rhyme-builder
description: Builds or updates the rhyme dictionary in the user's Songwriter Tool Kit, with a chosen size and their own slang words. Use when the user asks to build, rebuild or add words to the rhyme list for the Songwriter Tool Kit. The Suno Song Kit has its own rhyme builder.
---

# Build the rhyme dictionary

The kit comes with 5,000 words. This makes the big list and puts it in the user's copy. The page only loads the small piece it needs, so a bigger list doesn't slow it down.

1. **Size:** use 50000 unless they ask for something else. `0` means every word, about 86,000, with lots of names and rare ones.
2. **Extra words (optional):** put them in a text file, one per line, like `rizz = fizz`. The new word borrows the sound of the real word after the `=`.
3. **Run it** in a folder inside the working directory. Files in /tmp can't be attached.
   ```
   pip install cmudict wordfreq
   python3 <this skill's folder>/scripts/build_rhymes.py --size 50000 --split kitdict
   ```
   Add `--extra my_words.txt` if they gave you words.
4. **Publish** everything in `kitdict/words/` and `kitdict/rhymes/` to their Songwriter Tool Kit artifact. Keep the folder names (`words/a.txt`, `rhymes/A.txt`) and use patch mode so the page and other files stay. Check the title first so it doesn't go into their Suno Song Kit.
5. **Tell them** the word count and any extra words it skipped.

If there's no shell or no network, say so. They can still add single words in the kit under Rhymes, **My words**.

To remake the starter list that ships with the plugin:
```
python3 scripts/build_rhymes.py --size 5000 --out ../songtoolkit/assets/rhymes.txt
```
