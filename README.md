# Xqhare

Hello there, I am Xqhare, a self-taught programmer passionate about systems programming and anything else I can break or learn!

I have been around computers for as long as I can remember. Be it watering the keyboard of the family PC when I was 3, (If plants need it to live, surely so do electronics!), getting my own, several kilos heavy, old IBM laptop with only a floppy drive and running windows 95 a year or so later. One of my core memories is playing around with the settings of the word processor until it was so unrecognisable to no longer be use able at all.

My programming journey started in the early 2010s with the Minecraft mod "ComputerCraft".
I spend almost an entire day trying to follow tutorials on how to make a simple auto-miner.
After some tinkering I still remember the excitement when I finally got it to move, only to realize I had put in two variables the wrong way around and the autominer started digging straight down instead of forwards.

After this I enrolled in the media course in my high-school. During A-levels, our teacher started out with us building websites using HTML and CSS only, after which he introduced us to JavaScript and MySQL as a database.
I spend a short time studying IT-Security where I had my first experience with using Linux and writing bash. 

After dropping out I transitioned to using Python for a few small scripts here and there.
In 2020, as the pandemic hit, I found myself with free time on my hands and decided to give programming a real try.
One of my oldest fascinations was the idea of software that generates a story, like in RimWorld or Dwarf Fortress, so I started the randomiserProject you can find in my repos.

I worked on and off on that project until, in 2022, I decided to switch things up. I made the move from windows to Linux as my main (and since then really only) operating system. First to Pop_OS! and Ubuntu, but now I am just running Debian stable everywhere.

In 2026 I made another decision to widen my horizons and bought myself a small ThinkCenter to use as my Home-Lab. So now I also dabble in Networking, Security and IT Operations as well.
I host my own [blog](https://blog.xqhare.net) and [website](https://xqhare.net), as well as my own private git server and many other things on there!

When I switched to using Linux, I was also "converted" to the church of rust by an acquaintance of mine who had evangelised it to me for a few months.

During that time I also picked up Neovim as my code editor.

As I learned rust I felt I was learning the language, while also learning how to use every crate I was relying on.

The thing that irked me most however, was my lack of understanding of what my code was actually doing. I do not mean conceptually, but literally. I was calling functions and integrating libraries to achieve a goal, without understanding just how exactly it was accomplished.

From then on, an idea formed in my mind: Why not write it all myself? No better way to learn how things work than doing that!

This idea has morphed over to years into the goal: to create a fully functional ecosystem of libraries and tools that I can use to build all my other projects.

I know I will not write something better and that is by no means the point.
I do this as a hobby, I want to learn things I don't know.

Because of this I operate under the `no external dependencies` rule, which means I restrict myself from using any libraries that are not written by me.
I only allow myself to use rusts standard library.
I count the [`futures`](https://crates.io/crates/futures) and [`libc`](https://crates.io/crates/libc) crates as part of the standard library; Fight me.

### External Dependencies Still in Use (Until I Can Get Rid of Them)

- [egui](https://crates.io/crates/egui) for GUI

### Already Implemented Libraries

- [Aequa](https://github.com/xqhare/aequa) - Home to the all important `XffValue` - The value my ecosystem is built around
- [Areia](https://github.com/xqhare/areia) - A library like the [Directories](https://crates.io/crates/directories) crate, with the additional support of hiding files
- [Athena](https://github.com/xqhare/athena) - A collection of small, but useful code like compression and checksums 
- [Fortuna](https://github.com/xqhare/fortuna) - A custom PRNG (pseudo random number generator)
- [Hades](https://github.com/xqhare/hades) - A library like the [signal-hook](https://crates.io/crates/signal-hook) crate, but a lot simpler
- [Hermes](https://github.com/xqhare/hermes) - A custom (and conceptually stupid but working) IPC Library
- [Horae](https://github.com/xqhare/horae) - A basic time and date library
- [Lono](https://github.com/xqhare/lono) - An audio backend linking [miniaudio](https://miniaud.io/index.html) (written mostly in C, with a small rust wrapper)
- [Nabu](https://github.com/xqhare/nabu) - Library for reading and writing `.xff` files (My own binary-file specification)
- [Neith](https://github.com/xqhare/neith) - A database (Old project, not in use and in need of a major rewrite to be useful)
- [Mawu](https://github.com/xqhare/mawu) - A library for reading and writing `.json`, `.toml` and `.csv` files
- [Talos](https://github.com/xqhare/talos) - A custom TUI library; Replacing [ratatui](https://crates.io/crates/ratatui)
- [Thoth](https://github.com/xqhare/thoth) - My replacement for [unicode-segmentation](https://crates.io/crates/unicode-segmentation). It took 2 years to learn enough about Unicode to then write it in a day or so (Only supports segmentation into graphemes, and does not support emoji at all for now (Rules `GB9c` through to `GB13` are ignored for those who care)).
- [Tyche](https://github.com/xqhare/tyche) - A custom CSPRNG (cryptographically secure pseudo random number generator) replacement for [`rand`](https://crates.io/crates/rand)

## About Me

- I'm self-taught in Rust, Python and a little C, with some classical education in JavaScript and MySQL.
- I'm a self-taught programmer, always eager to learn.
- Currently, I'm solving problems only I have and make for myself.
- I'm creating bugs since first programming an auto-miner, using Lua, in a Minecraft mod called `ComputerCraft` sometime in the early 2010s.
- I have a small, one server, home-lab to learn a bit of everything.

## 💌 The Quote I Code By

"You copied that function without understanding why it does what it does, and as a result your code IS GARBAGE. AGAIN."
~ Linus Torvalds

## Skills
<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vim/vim-original.svg" height="40" alt="vim logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" height="40" alt="javascript logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" height="40" alt="python logo"  />
  <img width="12" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/54cfe13ac10eaa1ef817a343ab0a9437eb3c2e08/icons/rust/rust-original.svg" height="40" alt="rust logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" height="40" alt="html5 logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" height="40" alt="css3 logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg" height="40" alt="mysql logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/sqlite/sqlite-original.svg" height="40" alt="sqlite logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" height="40" alt="linux logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bash/bash-original.svg" height="40" alt="bash logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/debian/debian-original.svg" height="40" alt="debian logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/ubuntu/ubuntu-plain.svg" height="40" alt="ubuntu logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" height="40" alt="git logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/markdown/markdown-original.svg" height="40" alt="markdown logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" height="40" alt="c logo"  />
  <img width="12" />
</div>

## Featured Projects
Get a glimpse of the projects I've been working on:

---

![GitHub Stats](https://github-readme-stats-fast.vercel.app/api/pin/?username=Xqhare&repo=nabu&theme=radical)
 
Nabu is a rust library to interact with .XFF files. .XFF files are my own specification of a JSON like binary data structure capable of storing arbitrary data.

---

![GitHub Stats](https://github-readme-stats-fast.vercel.app/api/pin/?username=Xqhare&repo=ananke&theme=radical)

Ananke is a terminal todo app for UNIX systems. It serves as an extended usage example and demo for my ecosystem and contains a lot more comments than my other projects.

---

![GitHub Stats](https://github-readme-stats-fast.vercel.app/api/pin/?username=Xqhare&repo=thoth&theme=radical)

Thoth is a Unicode grapheme separation library. Thanks to it I now have a love-hate relationship with Unicode! (It's complicated, don't ask.)

---
![GitHub Stats](https://github-readme-stats-fast.vercel.app/api/pin/?username=Xqhare&repo=talos&theme=radical)

Talos is a custom TUI library that I made for fun. It is actually extremely performant, and easy to use.

---
![GitHub Stats](https://github-readme-stats-fast.vercel.app/api/pin/?username=Xqhare&repo=horae&theme=radical)

Horae, my date and time library, thought me one thing: Everybody is right in saying "Don't mess with timezones!"

---

## GitHub Stats
I found these, so of course I need to include them:

![GitHub Stats](https://github-readme-stats-fast.vercel.app/api?username=Xqhare&show_icons=true&theme=radical)
![GitHub Stats](https://github-readme-stats-fast.vercel.app/api/top-langs/?username=Xqhare&theme=radical&langs_count=5&layout=donut-vertical)

## Future Goals
My future goals include:

- Continuing to build projects and experiment.
- Expanding my code-base with more libraries, so that I don't need to use any external dependencies. At some point.

## 🌈 Fun Facts by Me!

"What would change if you could only ever create an object once?" - "Nothing for most object-oriented programmers!"

`libc` is one of the few pieces of software, that is neither a dependency nor part of the environment, but also both at the same time.

When designing software, always assume the user has found themselves in a brief bit of insanity, paired with general amnesia.

FAFO? Why are we talking about a "Fast-Ahead-of-Formation-Optimization" CPU scheduler?

---

This many people have had the misfortune of visiting this page:

![](https://api.visitorbadge.io/api/VisitorHit?user=Xqhare&repo=github-visitors-badge&countColor=%237B1E7A)
