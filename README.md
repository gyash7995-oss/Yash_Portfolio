# Yash Gupta Portfolio

A story based personal portfolio website. Visitors open a door, walk in, and read my story chapter by chapter as they scroll.

## About me

I am Yash Gupta, a first year B.Tech student in Computer Science and Artificial Intelligence at Newton School of Technology, Rishihood University. I like building useful things for real problems.

## How the story works

1. **The door.** The site starts with a closed door. Click it (or the "Open the door" button) and the door swings open and you walk in.
2. **Hello.** My name builds itself letter by letter, with soft moving light behind it.
3. **The chapters.** Scroll down to walk through the story:

| Chapter | Title | What it shows |
| --- | --- | --- |
| 1 | Who I am | A short profile and my skills |
| 2 | My education | College (studying now) and school (completed) |
| 3 | What I built | RAMPART, BuildGuard AI, Smart Food Waste Management System, Skylen, Hospital Management System |
| 4 | My win | Eureka 2026, winner |
| 5 | Events I joined | ViCoDathon 2026, International Mathematics Olympiad 2022, 3D Educational Workshop |
| 6 | What I like | Artificial Intelligence, Software Engineering, Hackathons, Practical Problem Solving |
| 7 | Let's write the next chapter together | Email, LinkedIn and GitHub |

A line on the left (or a thin bar at the top on smaller screens) shows how far you have read.

## Features

* Door opening intro
* Name that builds itself letter by letter
* Profile text that lights up word by word as you read
* Education timeline that draws itself as you scroll
* Project cards that tilt in 3D and glow under the mouse
* Eureka card with a light sweep, a trophy pop and sparks
* Interests that move across the screen in two ribbons
* Soft light that follows the mouse, and buttons that pull toward it
* Dark mode and light mode with a toggle button
* Works on phones, tablets and computers
* Calm version with no movement for people who turn on reduced motion

## Built with

* HTML5
* CSS (custom properties, grid, flexbox, keyframe animations)
* Plain JavaScript (no frameworks)
* Google Fonts: Bricolage Grotesque, Instrument Sans, JetBrains Mono

Everything is in one file, `index.html`. There is nothing to install and no build step.

## Files

```
Yash_Portfolio/
  index.html    the website
  README.md     this file
  .gitignore    files Git should ignore
```

## Run it on your computer

Open `index.html` in any modern browser (Chrome, Edge, Safari or Firefox).

## Deploy on Vercel

1. Go to vercel.com and sign in with GitHub.
2. Click **Add New**, then **Project**, and import `Yash_Portfolio`.
3. Leave **Framework Preset** as **Other**. Leave the build command and output directory empty.
4. Click **Deploy**.

Every time you push to the `main` branch, Vercel updates the site by itself.

## How to edit

* **Text:** search `index.html` for the words you want to change and edit them.
* **Colors:** change the values at the top of the main `<style>` block, inside `:root`. The light mode colors are in the two blocks right below it.
* **A new project:** copy one `<article class="card">` block in Chapter 3 and change the name and description.

## Contact

* Email: gyash7995@gmail.com
* LinkedIn: https://www.linkedin.com/in/y4gs7va
* GitHub: https://github.com/gyash7995-oss
