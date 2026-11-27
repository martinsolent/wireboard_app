# I needed a simple wireframing tool, so I built one

*How to vibe-code a browser app for students, without writing the code.*

![Wireboard showing a web page linked to an iPhone screen](../assets/wireboard.png)

[![Watch the 70-second Wireboard promo](images/promo-video.png)](https://martinsolent.github.io/wireboard_app/assets/wireboard-promo.mp4)

You can [open Wireboard](https://martinsolent.github.io/wireboard_app/), [work through the tutorial](https://martinsolent.github.io/wireboard_app/wireboard-tutorial/tutorial_audio.html) or [look at the code on GitHub](https://github.com/martinsolent/wireboard_app). This post is about how it got made, and how you could make something like it for your own teaching.

## Why I went looking for something else

I've used Miro for a long time, both for my own wireframes and mock-ups and with students on an introduction to user experience (UX) module. A wireframe is a rough, grey-box sketch of a screen: where the heading goes, where the buttons sit, what links to what. It's the first thing I want UX students to get comfortable with, before colours and fonts get in the way.

Two things kept getting in the way. The first was sign-up. Getting a whole class onto a platform has always been a hassle, and the time it takes is time not spent on design.

The second was a change on Miro's side. Its wireframing was reworked, and to do some fairly basic things you now go through its AI features, which need a paid subscription. For a first-year class that just needs boxes, buttons and arrows, that's a bad fit.

So I asked myself a simple question. Could I vibe-code something really simple that runs in the browser?

## What I actually wanted

I knew what I didn't want. No accounts, no installation, no app store and no server. I wanted a single file. Students could download it and double-click it, or open it from a web link, and their work would stay in their own browser.

That choice has a cost, and I went in knowing it. If work lives in the browser, it isn't in the cloud. Clear your browsing data and it's gone. Move to another computer and it isn't there. The fix is that students save a project file and open it again later. It's a JSON file, a plain text file the app writes out and reads back in. That's one more thing to teach. But it's honest, it's free, and it keeps the tool small.

What I was after was a focused tool: one that does the job my lesson needs and nothing else, rather than a big platform I have to bend my teaching around.

## What "vibe coding" meant here

I didn't write any code. I described what I wanted to Claude in plain English, it wrote the app, and I tried it out. When something was missing or wrong, I said so and it changed the app. That loop is what people call vibe coding.

Every change below came from a message I typed, or dictated, into the chat. I've quoted those messages as I sent them, lightly tidied where dictation mangled a word, so you can see how ordinary they are.

Here's the whole thing at a glance.

![Timeline of the 14 requests over three sessions](images/timeline.png)

## Round 1: the first ask

This was my first message, sent just after midnight on 17 November:

> Miro recently updated that app which makes doing basic prototyping difficult outside using the AI and paying for it. I would like a browser based whiteboard style wireframing for web apps and websites with just basic components that can be dragged and dropped into position and then can be previewed. Also that they can link screens together, but keeping everything simple with generic UI. Make it as a HTML document with embedded JavaScript and style sheets.

That message isn't clever. It says what the problem is, what kind of thing I want, who it's for, and what format it should come in. The last line matters more than it looks. "A HTML document with embedded JavaScript and style sheets" means one file with everything inside it, and that's what makes the whole download-and-double-click idea work.

What came back was already usable. There was a board you could pan and zoom with screens laid out on it. There were 26 grey wireframe components, such as headings, text, buttons, form fields, nav bars, cards and tables, which you could drag onto a screen. You could select any of them and change its wording, and you could link a button to another screen. A Preview button let you click through the result like a real prototype. Work saved in the browser automatically, and a Project menu let you save or open a project file. It opened with a small example project so it didn't look empty.

Claude was also upfront about what it hadn't tested. It had checked that the page loaded, that a component could be added and that a link worked in preview. It said dragging and touch use were untested, and that the download buttons wouldn't work inside the Claude page itself, only in the downloaded file. That habit, saying what it hadn't checked, turned out to be one of the most useful things about working this way.

## Round 2: show, don't tell

A few hours later I wanted phone frames, so I could show students a mobile layout inside something that looked like a phone. Rather than describe one, I attached a picture of a plain phone mock-up and wrote:

> I need some components that are phone bezels, as in this image. Maybe some of them that are current iPhones and a representative of Android.

A picture saves a lot of words. I got four frames: an iPhone with the pill-shaped cut-out, a larger Pro Max, an older iPhone with a notch, and an Android phone with a punch-hole camera. Drop one onto an empty screen and the screen resizes to fit.

Claude told me the screen sizes were from memory of current iPhone and Pixel sizes, not looked up, and suggested I check them if exact dimensions mattered. For grey-box wireframes they don't, but I liked being told.

## Round 3: the things you only notice by using it

Then I actually used it, and a handful of small annoyances turned into one message:

> Can it start off with a blank canvas to drag out components on? Also, I might have missed this, but is there a reset button or a clear button to clear the canvas? Also, can things be locked and unlocked on the canvas so they don't get accidentally moved? And when it comes to the preview, can there be a screen which is the starting one for the flow, and that can be edited and adjusted?

None of these were in my first message because I didn't know I wanted them until I sat down and wireframed something. The example project was nice, but students should start with a blank page. I kept knocking the phone frame out of place, and the preview always started from whichever screen I happened to have selected.

All four went in together:

- It now opens on one blank screen, with the example tucked away in the Project menu.
- There's a "Clear all" button, and Undo brings everything back.
- A selected component can be locked, so it can't be moved, resized or deleted.
- Any screen can be set as the start of the preview, marked with a ▶ symbol.

It's fine to batch small requests like this. When a change is bigger, I've found it better to ask for one thing at a time.

## Round 4: light and dark

> And functionality for switching between dark and light mode.

That's my whole message. What I liked here was that Claude noticed it could mean two things. It took the obvious reading, a button that switches the tool's own colours, and kept the wireframes white. Then it asked whether I'd meant dark versions of the wireframes, so students could mock up dark-mode designs, and offered to add that too. When your request is vague, a good answer either asks or tells you which reading it took.

![Wireboard at the end of the first day](images/end-of-day-one.png)

*Wireboard at the end of the first day: two screens, a phone frame and a link between them.*

## Round 5: getting work out

Students present their designs in slides and write them up in documents. So:

> Is it possible to have the screens downloaded as image files as an export, so they can then be used in presentations or documents?

The Project menu gained "Selected screen as PNG" and "All screens as PNGs". The images come out at double size so they stay sharp on a projector. Claude flagged that it had tested this in Chrome but not Safari, which is the browser most likely to refuse this kind of export. It added a clear message for if that happens, rather than letting it fail silently.

## Round 6: a promo video, and the bug it showed me

> Create a short promotional and explainer video.

I didn't really need a video. I wanted something to show colleagues, and something to put at the top of the tutorial. Claude filmed the real tool being used, driving it automatically and recording the screen, and added captions. It wasn't a mock-up.

Watching it, I spotted something I'd missed in the app. In dark mode, the phone frames had white square corners poking out behind their rounded edges. So my next message did two jobs:

> First, in dark mode, the phone bezel has a white square corner background. So add a fine white border that hugs the bezel, including the corner radius. Yes, add voiceover to the video.

The corners were fixed, the fine white outline went in, and the video was re-filmed with a synthetic British voice reading a line per scene. Claude pointed out that it couldn't listen to audio, so it hadn't heard the result. It asked me to check how it said "Wireboard", "HTML" and "AI".

The lesson here surprised me. Making the video was a test. Seeing the tool from the outside, at full screen, showed me a problem I'd been looking straight past.

## Round 7: a tutorial for students

> Create a step-by-step tutorial for the main features of this application, mainly the ones that were portrayed in the promo. Can you create images to go alongside these step-by-steps?

I already had a set of saved instructions in Claude for this kind of page. Claude calls these skills. Mine describes how I like a screenshot tutorial built: big readable text, a "mark as done" tick on each step, narration, and accessible colours. Claude followed it.

Claude drove the app itself to take each screenshot, and drew pink outlines and labels around the buttons to click. It then built the rest of the tutorial:

- It wrote the step-by-step instructions.
- It recorded a narration clip for each step, and students can switch to their own browser's voice if they prefer.
- It produced a 16-step page that works one step at a time or as one long page and prints cleanly.

### A caveat on annotations

This isn't unique to Claude. AI-drawn annotations such as highlights and arrows are often not very good now, though they will probably improve over time.

That was day one. I had a working tool, a video and a tutorial.

## A week later: using it for real

I then used Wireboard for a week before asking for anything else. That gap was useful. The requests that came next were the kind you only find through actual use.

## Round 8: making phone screens feel like phones

> More component options, certainly to do with tab bars and title bars that are compliant with Apple and Google. Maybe group them together, as a lot of the components are very much web browser based.

Most of the original parts were web parts. That's fine for a website, but when students design an app they need the bars that phones actually have: the status bar at the top, a title bar, a tab bar at the bottom.

Before building anything, Claude checked the current design guidance from Apple and Google rather than relying on what it remembered. It found that since iOS 26, Apple's tab bars and title bars float above the content as rounded glass shapes. It also found that Google's latest Material design has a shorter bottom navigation bar than before. It built to those.

![The components panel on day one and day two](images/palette-before-after.png)

The components panel now has a switch at the top for All, Web, iOS and Android, and each group folds open and closed. The iOS group has a status bar, two kinds of title bar, the floating tab bar, a search field, a segmented control, a grouped list, an alert, an action sheet and a keyboard. The Android group has its own equivalents, plus a floating action button, filter chips and a snackbar.

The clever part is that they place themselves. Click "Status bar" and it goes to the top of the phone. A title bar goes under it, and a tab bar goes to the bottom. Tab icons are even picked from the tab names, so a tab called "Profile" gets a person icon.

![An iOS screen built from the new parts](../wireboard-tutorial/images/14-add-the-phone-bars.png)

## Round 9: "I can't see that"

This one is my favourite, because the message was so short:

> There needs to be a feature to lock a component or a screen. I can't see that.

Locking components had existed since round 3. But it was a button tucked away in the side panel, and I couldn't find it. Locking a whole screen didn't exist at all.

Claude didn't argue that the feature was already there. It agreed it was too hidden and moved it onto the board. Select anything and a small padlock appears just above its corner. Every screen has a padlock next to its name, which locks the screen and everything on it.

![Before and after: the lock moved from the side panel onto the board](images/lock-before-after.png)

If I, the person who asked for the feature, couldn't find it, students would have no chance. "I can't see that" is a perfectly good bug report.

## Round 10: red lines

> The mechanism to acknowledge that a component is centred within a parent element, such as a screen, like a red line appearing in the centre.

Anyone who's used Figma or PowerPoint knows the red guide lines that appear when something lines up. Without them, students spend ages nudging a heading a pixel at a time and still aren't sure it's centred.

Now, when you drag something near the middle of a screen, it pulls into place, a red line runs through the centre, and a small label says "Centred horizontally". The same pull works for the edges and middles of other components, and the edges of the screen. Hold Alt and it lets go. There are also two buttons that centre the selected thing in one click.

![The red centre line while dragging a heading](../wireboard-tutorial/images/04-centre-with-the-red-lines.png)

## Round 11: even spacing, and a bug found on the way

> I want to be able to evenly space gaps between items.

This sounds small. It turned out to need something the app didn't have at all, which was selecting more than one thing at a time. You can't space three cards evenly if you can only select one of them.

So Claude added that first. You can Shift-click components to add them to a selection, or hold Shift and drag a box around them, or select everything on a screen with Ctrl + A. With several selected, the side panel offers "Space evenly", which keeps the first and last where they are and makes every gap between them equal. There's also "Set the gap to" for an exact number of pixels, plus buttons to line up edges or centres.

![Three cards spaced evenly, with the spacing tools in the side panel](../wireboard-tutorial/images/08-space-them-evenly.png)

It also does this while you drag. Move a card between two others and red markers show the gap size on each side when they match.

![Red markers showing equal gaps while dragging a card](../wireboard-tutorial/images/09-equal-gaps-as-you-drag.png)

While testing this, Claude found a bug that had been there since day one. If you clicked straight from the X box in the side panel to the Y box, whatever you typed into Y was lost. I'd never noticed it, but a student typing in exact positions would have. It was fixed in the same round.

Claude was also straight about two limits. "Space evenly" can come out a pixel uneven when the space doesn't divide neatly, in that test 67, 66 and 67, so "Set the gap to" is the one to use for exact numbers. And selecting several things needs a keyboard, so it won't work on an iPad yet.

## Round 12: keeping the guides honest

By now the video and tutorial were out of date. They showed the old components panel, no padlocks and no red lines. So:

> Update the videos and walkthroughs, as they don't match the updates and UI changes.

The video was re-filmed from scratch at 70 seconds with a new script. The tutorial was re-shot and grew from 16 steps to 21, with new steps for the red lines, selecting several things, even spacing, choosing iOS or Android, the padlocks and the phone bars.

One thing went wrong here. The night before, I'd made some text-only edits to the tutorial page in a different chat. When Claude went to publish the new version, it was blocked rather than silently overwriting my changes. It read what I'd changed, found that the new tutorial already covered the same ground with screenshots, and carried over the three tips mine had that its version didn't. Then it told me exactly what it had done.

That's when I really understood why I keep my code on GitHub. Two chats editing the same file is exactly the mess version control is there to prevent. More on that below.

It also shows why being organised matters when you vibe code. You end up downloading files, testing them, and asking Claude for new versions, so it's easy to lose track of which file is current. Claude is just as useful on your phone as on your computer, which is both the good and the bad of it. When I'm out and about, I can pick up a project from my phone and carry on. I sometimes work on the app on the bus, and if you see me there, I'm not doom-scrolling TikTok. I'm fully locked in and being productive. The catch is that this work doesn't all happen in one project. Chats start on different devices, so I have to pull them back together into the main project flow myself.

## Round 13: into my GitHub repository

The last step was getting everything into the copy of the project on my Mac, where it's tracked with Git:

> This is a connection to my local repo for the Wireboard app. Can you check its contents and update the new files within it?

I connected the folder through the Claude desktop app. Claude looked through it first. It found the app file was already the latest version and left it alone. It also noticed my tutorial page had extras I'd added myself, a video player at the top and links back to the app and the GitHub page, and kept them. Then it brought in the new screenshots, the narration, the new video and a fresh screenshot for the README.

Thirteen old screenshots were no longer used by any step. Claude asked my permission before deleting them. It didn't commit anything, so I could review every change in GitHub before pushing it live. I have GitHub Pages set to publish the site whenever I push, so one push updates the app, the tutorial and the video for everyone.

## Where it is now, and what it can't do

Wireboard does what I need for an introductory UX class:

- web, iOS and Android parts
- phone frames, linked screens and a click-through preview
- red guide lines and even spacing
- locking parts and whole screens
- light and dark mode
- PNG export for slides, and a standalone prototype page students can share

It runs from one HTML file of about 115 KB.

It has real limits, and I tell students about them up front:

- Work lives in the browser. Clear your browsing data, or switch computers, and it's gone unless you downloaded a project file. It's worth making "download your project file" the last step of every session.
- There's no working on the same board together. Students share by sending the project file or the prototype page.
- Selecting several things needs a keyboard.
- The phone sizes are approximate. That's fine for wireframes, but not for pixel-perfect work.

All of these could be changed later. For now, I'd rather have a small tool that does exactly what my lesson needs.

## Before you start: the two accounts you need

You need two free accounts to work this way. You may want to pay for one of them later.

### Claude

Sign up at [claude.ai](https://claude.ai). The [free plan](https://claude.com/pricing) costs nothing and works on the web, the desktop app and mobile. It can search the web, create files and run code, it remembers across conversations, and it can make artifacts, which is how the first version of Wireboard appeared as a working page right in the chat. The catch is usage: you get a limited amount every five hours and every week.

The [Pro plan](https://support.claude.com/en/articles/8325606-what-is-the-pro-plan) gives you more usage, priority access when Claude is busy, and longer, multi-step tasks. [Claude's pricing page](https://claude.com/pricing) lists more:

- Projects, which keep your chats and files for one piece of work together
- more Claude models
- the ability to hand off and schedule tasks
- Claude Code, which is aimed at people working directly with code
- Claude in Chrome, which lets Claude work in your web browser

My advice is to start on the free plan with something small. A build like this one, with videos, narrated tutorials and many rounds of screenshots, uses a lot more than a single small tool would. If you find yourself hitting the limit in the middle of a session, that's the point to think about Pro. Prices change, so check the current prices on [Claude's pricing page](https://claude.com/pricing) before you sign up.

### GitHub

Sign up at [github.com](https://github.com). [GitHub Free](https://docs.github.com/en/get-started/learning-about-github/githubs-plans) lets you keep unlimited public and private repositories (a repository, or "repo", is just a project folder that GitHub looks after). Two things make it worth having.

The first is version control. Every time you save a set of changes, called a commit, GitHub keeps a snapshot with a short note of what changed. If a change breaks something, you can see exactly what changed and roll back. When two chats edited my tutorial on the same night, that history made it easy to see what had changed. If you'd rather not type commands, the free GitHub Desktop app does all of this with buttons.

The second is hosting. [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages) takes the HTML, CSS and JavaScript files in a repository and publishes them as a website. With a free account, the repository has to be public for Pages to work. That means anyone can see your code, which for a teaching tool I'm happy with. GitHub's rules also say Pages isn't for running a commercial business or selling software, so it suits teaching tools like this.

## How to make your own focused tool

Here's the process I'd follow again, whether you're a teacher, a trainer or just someone with a job a big platform does badly.

1. Start from a real frustration in a real lesson. Mine was sign-ups and a paywall getting in the way of week one of UX. A specific pain gives you a specific tool.
2. Write the first message like you'd brief a colleague. Say what the problem is, who will use the tool, what it must do and what it must not need, such as accounts or installing anything.
3. Ask for one HTML file with everything inside it. That one decision gives you a tool students can download, open offline or reach from a link, with nothing to set up.
4. Use it the way your students will, before asking for more. My best requests came after a week of real use.
5. Show, don't describe. A screenshot or a picture of what you mean saves a paragraph and a round of misunderstanding.
6. Keep each request small. Batch tiny fixes if you like, but give bigger features their own message. One of my one-line requests needed a whole new feature built underneath it first.
7. Say plainly when you can't find something or it looks wrong. "I can't see that" led to the best change in the whole project.
8. Ask what hasn't been tested, and test that yourself. Claude told me every time. Phones, tablets, Safari and audio were the usual gaps.
9. Make the video and the tutorial, then redo them when the screens change. They're useful for students, and making them is a test in itself.
10. Put it on GitHub early. You get an undo history for the whole project and a free place to host it.

## A starter prompt you can adapt

Copy this, fill in the brackets, and send it as your first message. Keep the parts about a single file and no accounts; they're what make the tool easy to share.

```text
I teach [subject] to [who: e.g. first-year undergraduates who don't code].
At the moment we use [current tool], but [the problem: e.g. everyone has to
sign up, and the feature we need is behind a subscription].

I'd like a simple browser-based tool that lets students [the one job:
e.g. sort cards into groups / build a timeline / label a diagram].

It must:
- run from a single HTML file with the JavaScript and CSS inside it
- need no accounts, no installation and no server
- save work automatically in the browser, and let students download
  and re-open a project file
- be readable and accessible: large text, good contrast, works with a keyboard

Start with an example students can see straight away, and keep the design
plain. After you build it, tell me what you tested and what you didn't.
```

Then open it, use it for real, and tell Claude what's missing in your own words.

## What I'd tell another teaching Practitioner

I didn't set out to build software. I set out to get a room of students wireframing in the first ten minutes of a session, without anyone stuck on a sign-up page. Wireboard took three working sessions and fourteen messages, and I didn't type a line of code.

It isn't finished, and it doesn't need to be. It'll change as my teaching does, and every change will be one more plain-English message and one more push to GitHub. If there's a tool you keep fighting in your classroom, try writing down what you actually need. You may find it's smaller than you think.
