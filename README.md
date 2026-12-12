# Pact — Pair & Act

A small accountability site for you and your buddies. Everyone writes what they
will do each day, everyone can see each other's progress, and anyone can send
anyone else a nudge or a cheer.

It is a static site (GitHub Pages) plus a free Firebase project that handles
sign-in and stores the data. Setup takes about 15 minutes, once.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `config.js` | Your Firebase settings (you paste these in step 4) |
| `sw.js`, `manifest.webmanifest`, `icon-*.png` | Let phones show notifications and add Pact to the Home Screen |
| `firestore.rules` | Who may read and write what (you paste this in step 3) |

## Setup

The Firebase console changes its wording now and then. If a label below is not
exactly what you see, look for the closest match.

1. **Create a Firebase project.** Go to <https://console.firebase.google.com>,
   add a project, any name. The free plan is enough. Analytics is not needed.

2. **Switch on sign-in.** Authentication → Sign-in method → enable **Google**.
   Also enable **Anonymous** if you want the "Use just a name" button to work.

3. **Create the database.** Firestore Database → Create database → production
   mode, any nearby location. Then open the **Rules** tab, replace everything
   with the contents of `firestore.rules`, and press Publish.

4. **Connect the site.** Project settings → Your apps → add a **Web app**.
   Firebase shows a `firebaseConfig` block. Copy its `apiKey`, `authDomain`,
   `projectId` and `appId` values into `config.js`.

5. **Put it on GitHub Pages.** Create a repository, upload every file in
   this folder. Then Settings → Pages →
   deploy from the `main` branch, root folder. Your site appears at
   `https://<your-username>.github.io/<repo-name>/`.

6. **Allow your site to sign people in.** Back in Firebase: Authentication →
   Settings → Authorized domains → add `<your-username>.github.io`.

7. **Start a circle.** Open your site, sign in, create a circle, press
   **Copy invite link**, and send the link to your buddies.

8. **Optional: Google Calendar sync.** Open
   <https://console.cloud.google.com/apis/library/calendar-json.googleapis.com>,
   pick the project with the same name as your Firebase project (Firebase
   made it), and press **Enable**. Nothing else is needed. Two things to
   expect: Google shows each person a "Google hasn't verified this app"
   notice the first time they connect (Advanced → Go to the site), unless you
   put the app through Google's review; and if the project's OAuth consent
   screen is in "Testing", only the test users listed there can connect.

## How it works

- **Circles.** A circle is a group of buddies. Each person has their own plan
  and can only edit their own. Everyone in the circle can read everyone's.
- **Invite link.** The link contains the circle's code. Anyone who has the link
  and signs in can join, so share it privately. The person who started the
  circle can remove people under Your settings → People.
- **Nudges and cheers.** Pick a person at the top, then Send a nudge or Send a
  cheer. It appears on their screen with one-tap replies: a nudge asks how it
  is going (On it, Stuck, On a break), a cheer can be thanked.
- **Pick one thing.** The card at the top offers one task to start: a missed
  task first, otherwise the top of the to-do list. The arrows on the card (or
  a sideways swipe on a phone) step through the other tasks, and the cross
  closes the card to a single line with a Show button.
- **Suggesting a task to a buddy.** Open a buddy's plan and the add form
  becomes "Suggest". The suggestion appears on their side under "Suggested
  for you" with Accept and Decline; only an accepted one goes into their
  plan, tagged with who it came from. You see Waiting, Accepted or Declined
  under their list and can withdraw a suggestion.
- **Meetings.** Tick "Meeting" when adding or editing a task (also in the
  calendar's add form). A meeting is striped in the plan and the calendar
  and runs on the clock: there is no Start button. You get the heads-up
  before it and a reminder as it begins, which stays until you press OK.
  While it is on, your card and your chip say "In a meeting". When its time
  is up (half an hour if no length is set) Pact ticks it off and logs the
  time, so it counts as time worked and shows in the calendar; a meeting
  from an earlier day is closed the next time you open Pact. "It ended
  early" on the card logs only the part that happened. If you reopen a
  meeting after it ended (it didn't take place), Pact leaves it alone from
  then on. A meeting is never marked Missed and "Pick one thing" does not
  offer it.
- **A meeting's link or place.** With "Meeting" ticked, a box takes the
  meeting's link or where it is held. A web address (https only) becomes a
  Join button on the task, on the "In a meeting" card and on the "Meeting
  now" reminder; anything else ("Room 4, in person") is shown as the place.
  Everyone in the circle sees it.
- **Repeating tasks and meetings.** The add form and the edit form have a
  "Repeats" choice: every day, on weekdays, every week, every 2 weeks or
  every month. The rule is kept in your private account document
  (`users/<you>`, field `repeats`); the tasks are ordinary tasks that Pact
  writes into your plan up to two weeks ahead, each time you open it.
  Removing one removes only that one. Editing one offers "Change this one
  only" or "Change this and later ones". "Stop repeating" (under More, or
  "Doesn't repeat" in the edit form) ends the rule and removes the later
  ones you had not started. Buddies see the tasks, not the rule.
- **The guide.** The first time someone lands in a circle on a device, a
  "How Pact works" guide opens: four steps to start, then every feature by
  area. The ? button at the top opens it again, and the sign-in page links
  to it.
- **Time worked and "taking too long".** Pact keeps the stretches a task was
  really in progress. The task shows the total ("42 min worked", in red when
  it is over the planned length), and the calendar's Day view draws the
  stretches as thin bars at the left edge. When a task in progress passes its
  planned length, or 90 minutes if it has none, a prompt asks whether to wrap
  up: Done, 15 more minutes, or Take a break.
- **Follow-ups.** More → "Done, follow up later" (or "Follow up" on a
  finished task) puts a "Follow up: …" task on a later day: tomorrow, in 2 or
  3 days, or in a week. On that day it offers "Got a reply", which closes it,
  and "Again", which sets the next one.
- **Reminders for things.** "Remind me at" in a task's edit form rings at
  that time on the task's day. Under Your profile → My reminders you can add
  reminders that are not tasks, once or repeating (every day, weekdays,
  weekly). They are private: saved with your account and visible only to
  you. All reminders ring while Pact is open; on a computer, "Install Pact as
  an app" keeps it running in its own window without a browser tab.
- **Your circles follow your account.** The circles you are in are kept with
  your account, so signing in with Google on a new device shows them without
  the invite link, and a "Switch circle" box appears in the header when you
  are in more than one. This and the saved reminders need the `users`
  section of `firestore.rules` to be published (setup step 3).
- **Two tasks at once.** Up to two tasks can be in progress at the same time
  (laundry running while you write). The card at the top shows both, each
  with Done and Not now; a third is refused until one is finished or put
  aside. There is one focus timer: "Focus on this" moves it to the other
  task.
- **Checklists.** A task can carry a list of things to tick off, such as a
  grocery list under "Groceries". Add one from the task's More menu; commas
  between things add several at once ("milk, eggs, bread"), up to 30. A
  small "2/5" button next to the task's time opens and closes the list.
  Buddies can open your list and see what is ticked, but only you can change
  it. Finishing the task ticks whatever is left on its list; ticking
  everything does not finish the task by itself. The list moves
  with the task to another day, and comes along unticked when a buddy joins
  the task.
- **Steps in the top card.** While a task is in progress its checklist is
  also inside the card at the top: fold it open or shut, tick steps, add
  steps. "Focus" on a step makes it the step you are on: the card shows the
  step in large type with the task named under it, the focus timer counts
  for it, and buddies see it too. "Step done" ticks it and moves to the next
  open step. Focus on a step of a task that hasn't started starts the task.
- **Earlier days.** "Earlier" at the start of the row of days (or the date
  box) goes back up to 30 days in the plan. A past day can be looked at, not
  planned. "Bring to today" moves a task into today's plan and opens it
  again, even one that was ticked off; a time of day that has already
  passed is dropped. "Do it again today" under More makes a fresh copy and
  leaves the finished one in place. In the calendar, pressing a task on a
  past day opens that day in the plan.
- **Google Calendar sync.** Your profile → Reminders → "Connect" (Google
  sign-in only). Pact asks Google for one narrow permission, "calendars this
  app made", makes a calendar called "Pact" in your Google Calendar, and
  keeps one event there for each of your tasks and meetings that has a time,
  in the circle you have open: title, time, length, a meeting's link or
  place, the checklist, and Pact's reminders (the heads-up minutes and a
  task's "remind me at"), so those also reach you when Pact is closed. A
  finished task gets a tick in its title; a removed one is removed. It goes
  one way: Pact never reads your other calendars, and an edit made in Google
  Calendar is overwritten the next time the task changes. There is no
  server, so it syncs while Pact is open, and Google's permission lasts
  about an hour: when changes are waiting, Pact shows a "Reconnect" button.
  "Turn off calendar sync" stops it and leaves the calendar in place; delete
  the "Pact" calendar in Google Calendar to remove the events. The
  calendar's id is kept in your private `users/{uid}` document so another
  device finds the same calendar.
- **Doing a task together.** Two ways in: on your own task, More → "Do it
  together" invites a buddy, who joins by accepting; on a buddy's plan, Join
  on one of their tasks adds it to your plan for the same day and time.
  Everyone keeps their own copy and ticks it off themselves, and each card
  shows who else is on it and how far they are ("Together with Sam · in
  progress"). When one person starts the task, the others get a chime and a
  prompt to start theirs. Later changes to the words or the time are not
  carried across to the other copies.
- **Nudging about one task.** On a buddy's plan, each open task for today has
  a Nudge button, and the card at the top of their plan has one for the task
  it shows. The nudge they receive names the task.
- **On a phone.** The views and the chat sit in a bar at the bottom of the
  screen, task cards show their actions as one row of icons, and the date,
  time and length boxes of the add form open on request.
- **Games hub.** The Games tab lists the games the circle plays, one button
  each; a button opens the game in a new tab. "Invite the circle" under a game posts an invite with a Play button to the
  chat and prompts everyone who has Pact open. The built-in list is the
  `GAMES` array near the top of the script in `index.html`. Anyone in the
  circle can add a game under "Add a game" (https links only); it is saved on
  their profile, shown to the circle with their name, and they can remove it.
- **Game time and stats.** Opening a game from Pact starts a timer. Press
  Done on the game (or "I'm done" in the bar at the top of the page) when you
  finish and the minutes are logged; the game's box turns green for the rest
  of the day. Opening another game while one is running ends the first at
  that moment, "Don't count it" drops a timer, and one left running for three
  hours is logged as played without a time. The times are what people report
  by pressing the buttons: Pact cannot see inside another site. Under the
  games, "This week" shows the days you played, your time and the circle's
  time, who played on which day, a line per person, and the games played
  most in the last four weeks with their average time.
- **Circle chat.** A small chat for the whole circle, in the side column
  (the Chat button at the top jumps to it and shows how many messages are
  new). Messages are up to 140 characters, are kept for about four weeks,
  and you can delete your own. A new message beeps and, with notifications
  on, shows on the device.
- **Private messages.** The row of people above the chat switches between
  Everyone and a private conversation with one buddy ("Message privately" on
  a buddy's plan opens it too). Only the two of you can read those messages:
  the database rules refuse everyone else, including other members of the
  circle. They run up to 500 characters and are kept for about four weeks.
  This needs the `dms` section of `firestore.rules` to be published (setup
  step 3); without it the people row simply doesn't appear.
- **Editing messages.** Your own chat messages, private or to the circle,
  have a pencil next to the bin. It puts the text back in the message box;
  Send saves the change and the message is marked "edited".
- **Stuck? Ask for a call.** Under the chat, "I'm stuck" sends a call-out to
  the circle. Everyone else gets a chime, a notification and a prompt with
  Join on Google Meet, Reply in chat and Not now; the Join button stays in
  the chat for two hours. Pact cannot create a Google Meet itself, so each
  person sets up their own Meet link once ("Set up my Meet link": start a
  new Google Meet, copy its address, paste it). After that the button reads
  "I'm stuck · start a Meet now": one click sends the call-out and opens the
  Meet. Only meet.google.com links are accepted.
- **Chat: collapse and clear.** The arrow in the chat's header folds the chat
  away (new messages are counted in the header). Clear hides the messages so
  far on that device only; nobody else's view changes, and "Show them" brings
  them back.
- **Editing.** Press Edit on one of your tasks and retype it. The same
  shorthand works as when adding: `Gym 18:00 45m fri` sets the time, the
  length and the day.
- **Comments.** Every task has a Comment button. Anyone in the circle can
  write on it (up to 140 characters) and the task's owner gets an alert.
  Comments are kept for as long as the task's day is in view, about four weeks.
- **Circle calendar.** Everyone's tasks, coloured by person, in two views.
  The Day view is a time grid: a task with a time is a block that starts at
  its time and is as tall as its length, so everyone can see when a person is
  taken. Tasks at the same time sit side by side. A task without a length is
  drawn half an hour tall with a dashed bottom edge. Press + or an empty spot
  to add an appointment; it is added to your plan for that day too. The Week
  view shows seven days side by side. Tap a name to hide or show that person,
  and tap someone else's task to open their plan.
- **Scheduling.** The add form has optional date, time and length boxes;
  leave the time empty for a task you can do any time. In the calendar you
  can move your own tasks:
  - Day view: drag a block to another time (it snaps to 15 minutes), drag
    its bottom edge to change the length, drag an untimed task from "Any
    time" into the grid to give it a time, or drag a block onto "Any time" to
    take its time off. Pressing a block lets you type the time and length.
  - Week view: drag a task onto another day (today or later) to move it
    there. Its time and length stay.
  - With a mouse you can grab a task anywhere. On a phone, drag it by the six
    dots (or the bottom edge), so swiping over a task still scrolls the page.
- **Copy and paste in the calendar.** Press Select, press the tasks you want
  (your own or a buddy's, on any day in view), then Copy. Paste them into any
  day from today on: "Paste here" on a day in the Week view, "Paste into this
  day" in the Day view, or, after pressing + or an empty spot, "Paste at this
  time", which puts the earliest copied task at that time and keeps the
  others at the same distance from it. Pasted tasks are new to-do tasks in
  your own plan with the same words, time and length; the originals stay.
  The copy is kept until you press Clear copied, so you can paste it into
  several days. With a keyboard: Ctrl or Cmd + click selects, Ctrl/Cmd+C
  copies, Ctrl/Cmd+V pastes into the day on screen, Esc leaves Select.
- **Order of the plan.** The plan and the calendar show the same tasks, so a
  change in one appears in the other. In the plan, timed tasks come first in
  time order and untimed ones follow. To move a task, drag it: with a mouse
  grab the card anywhere that isn't a button, with a finger grab the six dots
  at its top right. Drop it on another task to reorder, or on a day in the row
  of days to move it to that day. The up and down arrow keys on the six dots,
  and Move up / Move down under More, do the same. Timed tasks always keep
  their time order among themselves; untimed tasks can go anywhere.
- **Dates.** Dates are links. Tap a day in the progress grid or a heading in
  the Week view to open it. "Show another day" reaches 30 days back and 60 days ahead; the add form's date box reaches up to 60 days ahead.
- **Task length and focus timer.** Pick a length when adding or editing a
  task. A task in progress has a focus timer: 15, 25 or 50 minutes (with a
  3, 5 or 10 minute break), or the task's own length. Buddies see that you
  are focusing, and finished blocks are counted on the task.
- **Reminders.** Under Your profile you can set how often the app asks "still
  on it?" (any number of minutes), and how long before a timed task you get a
  heads-up. When a timed task's start time comes, a "Time to start" prompt
  appears with Start now, In 5 minutes and Not now.
- **Missed tasks.** A timed task that still isn't started 15 minutes after
  its start time is marked Missed: red in the plan, a red frame in the
  calendar, and counted next to the day's progress ("2 of 6 done · 1
  missed"). Tasks left undone on a past day are marked the same way. When a
  task tips over into missed while Pact is open, you get a chime, a
  notification and a prompt with Start now, Move to tomorrow and Not now.
  The top card puts the earliest missed task first, and the "still on it?"
  check names it when nothing is in progress. Buddies see the same marks.
- **Sounds and notifications.** Sounds are on unless you switch them off;
  notifications you switch on once under Your profile, per device. Sounds: a three-note chime when a timed task starts, a short beep
  for heads-ups, nudges and comments. A browser only lets a page make sound after you have clicked, tapped
  or typed on it since it loaded; when a sound is held back for that reason,
  the prompt says so. The sound that comes with the notification itself is
  the device's own and is set in its notification settings for your browser. Notifications appear on the device when Pact is not the window you
  are looking at. "Test it now" shows all three. On an iPhone or iPad,
  notifications need Pact added to the Home Screen first (Share → Add to Home
  Screen); that copy starts signed out, so sign in with Google there and
  paste your invite link.
- **Nudge preference.** "How buddies should nudge you" changes three things:
  the wording of nudges and self-checks you receive, the note ideas your
  buddies are offered, and, for "mostly cheers", the cheer button comes first
  and a nudge takes a second tap.
- **Month in review.** On the last day of each month, and only then, each
  person gets a few plain observations about that month (completion rate,
  strongest weekday, timed against untimed tasks, repeated tasks) with
  something to try, plus a short summary for the circle.
- **Planning ahead.** Pick a day in the day row, or end a task with a day:
  `Gym 18:00 45m fri`.
- **Profile.** Under Your profile you can add a one-line goal, up to four
  focus areas, and how you like to be nudged. Buddies see these when they
  open your plan.
- **Progress.** Each person has a streak, a count for today and the last
  seven days, and a four-week grid. Each day in the grid has a bar that fills
  as that day's plan gets done.
- **Two accounts, one person.** Someone who joined twice (once with just a
  name, once with Google) can bring the old account's tasks into the one they
  keep: sign in with the account to keep, open Your profile → People → "Have
  two accounts in this circle?", pick the other account and press the button.
  Every day's tasks are copied over with their times, lengths and done marks;
  tasks already there are skipped, so it is safe to run twice. An empty
  profile also takes the other account's goal and preferences. The old
  account keeps its copy until it leaves or the circle's starter removes it
  under People. Comments stay with the old account's tasks.
- **Theme.** The sun/moon button switches between light and dark. Without a
  choice, the site follows the device setting.

## Limits worth knowing

- Nudges, reminders, sounds and notifications work while the site is open (a
  background tab on a computer is fine). They do not arrive when the site is
  closed, and a phone stops a page shortly after you switch away from it or
  lock the screen. For those times, turn on Google Calendar sync, or use a
  task's "Add to calendar" link, which hands the reminder to your calendar
  app. Real push notifications would need
  a server that sends them (a paid Firebase plan or a scheduled job) and extra
  code.
- "Use just a name" accounts live in one browser. Clearing that browser's data
  loses access to that identity. Google sign-in works across devices.
- The values in `config.js` are not secrets. The rules in `firestore.rules` are
  what protect the data, so do publish them (step 3).
