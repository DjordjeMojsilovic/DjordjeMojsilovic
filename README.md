<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DjordjeMojsilovic/DjordjeMojsilovic/main/assets/banner-evening.webp">
  <img src="https://raw.githubusercontent.com/DjordjeMojsilovic/DjordjeMojsilovic/main/assets/banner-day.webp" alt="Djordje Mojsilovic. Mountains with snow above a sea of clouds." width="100%">
</picture>
</p>

Hey, I'm Djordje, a Serbian from Switzerland.

I'm a Software Engineering Apprentice at Google in Zürich. I'm also a cofounder of [Avtoris](https://avtoris.studio), where [Ayaan Khan](https://github.com/khan-ayaan) and I build brand identities, websites and software for businesses.

I build my projects with Claude. At the same time I learn to write Python, Java, HTML and CSS without it, so that it doesn't do the learning for me. I'm interested in quantitative finance, and I play basketball in a club, because sometimes you just need to hoop it out.

## Claude Playbook

My notes on how I work with Claude: the setup, the prompts and my mistakes. You can copy it.

I use Claude almost every day, and what I like most is the architecture behind it: which model plans, which one builds, who checks the result, and when one agent is enough. I like this topic too much to keep it to myself, so I wrote it down in 13 modules, from the first prompt to pipelines with several agents.

[Read it](https://djordjemojsilovic.github.io/Djordjes-Claude-Playbook/) · [Repo](https://github.com/DjordjeMojsilovic/Djordjes-Claude-Playbook) · MIT license

## Basketball Checker

Enough about Claude. I wrote this game and its bot without AI, as my own project at the end of a Python course.

For me it was clear from the start that it had to be something with basketball, but I also wanted a board game. So I took checkers. Each team has a basket, and there is only one ball. You move diagonally, you pass in a straight line, and if you jump over the player with the ball, it's yours.

<p>
  <img src="https://raw.githubusercontent.com/DjordjeMojsilovic/DjordjeMojsilovic/main/assets/basketball-checker.gif" alt="The bot plays a game against itself on a board of 11 by 9 squares, with a basket at each end." width="280">
</p>

The bot collects every possible move, gives each one a score and plays the best one. It still sees only one move ahead. Of course I couldn't resist and added a mode where you just watch two bots play against each other.

I used AI only for the test and for help with the README in the repo. The test lets the bot play 5,000 games against random moves and 5,000 against itself, and this is what came out:

* Against random moves, the bot wins 97.6% of the games that end. 94 games had no winner.
* Against itself, White wins 65%, but about 50% would be fair. When a player keeps the ball too long at the basket, the other team gets it. My code always gives it to the first piece in the list, and for White this piece stands closer to the basket. With this line changed, White wins 50%. The mistake is still in there.
* The team that starts with the ball wins only 43%, and I don't know why yet.

With `python simulate.py 5000` you get the same numbers.

[Code and method](https://github.com/DjordjeMojsilovic/basketball_checker) · Python, Pygame

## Holm

From here on, Claude is back. Holm is a small community project that I work on with friends. It's an app for Windows and Linux that shows your music, messages and downloads in a notch at the top of the screen, like the Dynamic Island on an iPhone.

[ademerci](https://github.com/ademerci) started it, we're all in one Discord, and I'm a regular part of it. So far I have [16 merged pull requests](https://github.com/ademerci/Holm/pulls?q=is%3Apr+author%3ADjordjeMojsilovic+is%3Amerged), most of them for the server behind the chat.

[holmnotch.ch](https://holmnotch.ch) · [Code](https://github.com/ademerci/Holm) · C#, Avalonia

## QFT

A budget app for apprentices in Switzerland. It tells you how much you can still spend today, so that your money lasts until payday.

<p>
  <img src="https://raw.githubusercontent.com/DjordjeMojsilovic/DjordjeMojsilovic/main/assets/qft-budget.webp" alt="QFT in German: where the money goes until payday, for food, subscriptions, free time, health and transport. The numbers are sample data." width="560">
</p>

The numbers in the picture are sample data, not my own budget.

It's also how I learn the finance part. Six simple models predict what you will spend, and each one is compared with the simplest guess there is: today will be like yesterday. The better a model was so far, the more it counts.

[Open QFT](https://qft.avtoris.studio) (you need an account) · Next.js, TypeScript, closed source

## AVTORIS Learn

It's free, in German, and made for IT apprentices in Switzerland: short lessons in Java, maths, business and chemistry. You can do the first lesson without an account. With every lesson, Gerald the beaver builds his dam a bit further. A wrong answer only says "Not yet", because nobody needs extra pressure before an exam.

[learn.avtoris.studio](https://learn.avtoris.studio) · JavaScript, Cloudflare Workers, Supabase, closed source

## Contact

Do you work on something cool, or do you want to talk about tech? Send me a message on [LinkedIn](https://www.linkedin.com/in/djordjemojsilovic).

These are personal projects. They have nothing to do with Google or Anthropic. The mountain photo is by [Gabriel Garcia Marengo](https://unsplash.com/@gabrielgm) on [Unsplash](https://unsplash.com/).

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DjordjeMojsilovic/DjordjeMojsilovic/main/assets/ridge-night.webp">
  <img src="https://raw.githubusercontent.com/DjordjeMojsilovic/DjordjeMojsilovic/main/assets/ridge-evening.webp" alt="The same mountains as night falls." width="100%">
</picture>
</p>
