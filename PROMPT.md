# Prompt

Build **Pomotide**, a very light pomodoro site where the ocean is the clock. The
sea rises while you focus and goes back out while you rest.

## Must do

1. **The user decides** the focus time, the rest time and the number of cycles
   (1 to 8), and sees how long that takes in all. It starts at the classic 25,
   5 and 4. Times are typed or picked with a slider. Box and slider cover the
   same range, 1 to 99 minutes, one minute at a time, and always agree. A
   mistyped time never breaks the page.
2. **Pomodoro.** Each cycle is one focus, then one rest, exactly as long as the
   user chose. The last cycle has its rest too.
3. **The tide is the clock.** It reaches the top exactly when focus ends, and
   the bottom exactly when the break ends.
   **Time left** is always shown too: a large countdown, also in the tab title.
4. **Progress.** Always clear which cycle this is and how many are left.
5. **Pause, skip or end**, during focus and rest alike. Pausing freezes the
   countdown and the tide for as long as the user likes, and says so. Skipping
   goes to the full rest, or on to the next focus. Pause is one round button
   next to the countdown, with a pause or a play symbol.
6. **From shore to shore.** On the home page the boat lies beside a small shore
   with a little hut. The whole shore is in view there, on every screen and
   however big it is. It stays in full view when the timer starts: first the sea
   rises and the countdown appears under it, never over it. Then the boat leaves
   and the shore falls away behind it. After the last rest the boat sails right
   and a bigger shore comes into view, with a bigger house, next to a warm
   message and a way to start again. The next voyage leaves from there, so every
   finished session reaches a bigger shore than the last: first a tall house,
   then a manor, then a castle. After that it stays a castle. No treasure, only
   houses. Ending early brings the boat to a shore no bigger than the one it
   left. A shore at rest never touches words or buttons, and one that passes by
   stays behind them.
7. **No sound.**

## Captivating

8. A big, pale moon behind the words, with the waves in front of it.
9. A small sailboat that truly rides the front wave. It crosses the page as you
   focus. As you rest it keeps sailing forward while the scene moves on past
   it: the moon drifts away behind, a new one comes up ahead, and the boat eases
   down to where it began. It never turns round, never sails backwards through
   the water and never leaves the wave, also when a rest is skipped or a session
   ends early. The turn of the tide is gentle, with no sudden change of speed.
   Nothing ever covers it: during a session the middle of the page is empty, and
   the countdown sits under the water, bottom right on computers and along the
   bottom on phones.
10. The sea has life in it: fish, then a whale near the bottom. They only come
    into view when the water is deep enough, so the end of a focus is a reward.
11. All of it slow and in quiet blues. It should be lovely to glance at and
    easy to ignore.

## Look and feel

12. White page, blue as the only colour, large areas of blue always wavy.
13. Minimalistic, warm and cozy: few words, soft serif type, rounded controls.

## Phones and tablets

- Everything fits without scrolling on phones and tablets, upright or sideways,
  including the space lost to browser bars.
- Made for thumbs: controls at least 44 px tall, sliders full width on phones.
- Sideways phones get two columns and a shallower sea.
- The scene keeps its shape: gentle waves, the whole boat in view, nothing
  hidden behind a notch.

## Very light

14. One HTML file, under 30 KB, and one tiny icon file. Nothing to install or
    build.
15. No requests after the page loads: no APIs, keys, libraries, fonts, images.
16. Movement uses only what the graphics chip does cheaply, since the page
    stays open for hours.

## Easy to find

17. The page says in plain words what it is, so that people searching for an
    ocean pomodoro timer can find it: in the title, in the description shown in
    search results, and in one short line on the home page. Everything it claims
    there is true.
18. A small wave icon, for search results and the browser tab.

## Limits

19. No unrequested features. Specifically not: sound, statistics,
    history, task lists, saved settings, themes, notifications.
20. Hosted for free on GitHub Pages, straight from the main branch.

## Needed for it to "just work"

- Time comes from the clock, so it stays right in a background tab or after the
  PC sleeps.
- The tab title shows the current cycle or break, and the site's full title on
  the home page.
- Words and buttons stay readable whether white or blue is behind them.
- Works by keyboard. For people who have turned animations
  off, only the tide itself moves.
