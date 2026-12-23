# Personal software manifesto

Imagine copying a screenshot of a confusing invoice. You want to read the
small print, ask about a charge, hide an account number and send it to someone.
How many applications should you have to open? How many times should you have
to find the same image or choose the same account?

Personal software should learn the shape of a person's work. The person
should be able to change that shape again.

## Make the next action obvious

**Start with a real routine.** Build for the person who will use the tool.
Watch them repeat the task, including the awkward recovery after something goes
wrong. Remove steps they do not need. Leave uncommon options available.

**Use names that explain themselves.** An application can have a personal
identity. A mod groups a recognizable job. An action says what will happen.

| Place | Example |
| --- | --- |
| Application | Dovie's Desktop Mods |
| Mod | Screenshot Tools |
| Action | Extract Text, Ask AI, Copy Image Path |

**Design for hundreds of enhancements.** Make the catalog searchable by task,
synonym and shortcut. Put frequent actions close at hand. Let someone reach
a single action directly without navigating the whole system.

**Put controls where the work happens.** Give a job the same mod name on
every platform. Each version of the mod owns its actions, rules, permissions
and recovery controls on that platform. For example, Remote Send on a phone
chooses participating computers, Remote Send on a computer controls paste
behavior, and Remote Send in a browser sets site rules. A person looking for
any of these choices should be able to start with Remote Send.

Reserve application Settings and Maintenance for the application itself,
including appearance, updates, backups and shared infrastructure. If a
setting changes only one mod, put it in that mod. Search and shortcuts can
link directly to the owning mod. Keep existing links and saved choices
working when controls move.

**Consolidate shared behavior.** Choose the AI provider once. Let the image
editor and clipboard use the same image. Give every feature the same way to
explain a missing permission. A new action rarely needs its own settings system.

**Keep enhancements independent.** A person can turn one off, understand what
stops running and keep using the others. A separate product makes sense when
someone would still want to install and maintain it on its own.

## Borrow expertise deliberately

**Look for existing solutions early.** Investigate libraries, components and
complete applications before building significant functionality. Count years
of ownership alongside the minutes it takes to generate the first version.

**Look for possibilities too.** A text layout engine might reveal a better way
to present a dense list. An annotation library might make a numbered walkthrough
almost effortless. Research can change what is worth building.

**Seek external expertise.** Find high-quality agent skills, tools and
practices that fit the actual job. Inspect who maintains them, how they work,
what they can access and how to verify the result. Revisit the choices as the
ecosystem changes.

**Treat polish as useful functionality.** A menu that works with the keyboard,
restores focus, stays on screen and reads well at high magnification is worth
using. Prefer proven components that deliver that care.

**Respect the platform.** Keep the same promise where features overlap. Let
each operating system use the controls people know and offer things it alone
can do.

## Keep it fast to use and change

**Protect responsiveness.** Measure the first interaction, repeated use,
memory, battery cost and idle behavior. Keep frequent actions ready and load
expensive work when requested.

**Make feedback fast.** Editing a label should not rebuild the world. Test the
affected behavior quickly enough to keep a person or an agent in the task.

**Keep personal development local.** Run the tests the change needs on a
fast local machine. Commit and push the tested change, then install it
directly on your devices and verify it works. Using your own software on
several devices still counts as personal use.

Skip GitHub Actions by default. Add shared checks when other contributors
need them.

**Coordinate changes across applications.** When two apps need to change
together, test the interface they share and update them together when
practical. A phone may be offline when the desktop updates. Keep the
previous interface working when possible. If an update breaks compatibility,
check versions before switching and explain which app needs an update.

Record the Git commit running on each device and keep the previous working
build available locally for rollback. To reproduce a known working combination
of apps, start with a short list of their commit hashes.

**Use formal releases sparingly.** Consider a release when other people
depend on updates, a distribution platform requires one, or a milestone
needs more than a list of commits to reproduce.

**Keep routine updates small.** Measure what the person actually downloads
for a first install and for a typical update. Fixing a clipboard shortcut
shouldn't mean downloading the keyboard and its dictionary again.

Keep small features together. When a large component rarely changes, weigh
the repeated downloads against the cost of updating it separately. If you
split it out, let the app handle compatibility and recovery. Show what will
change and how much it will download in one place.

**Verify at the right depth.** Run focused checks as you work. Before a release,
exercise installation, interaction, upgrades and recovery. Run longer regression
and performance checks regularly. Bring discoveries back to the next change.

## Keep control with the person

**Give people and agents the same well-defined actions.** Support a native
interface, commands and structured results. The same permission and confirmation
rules follow the action wherever it begins.

**Make trust understandable.** Approve a device for a specific purpose once.
Show where data is going. Make revocation easy. Keep routine use quiet and
require fresh consent when the scope changes.

**Own the configuration.** Keep portable, readable preferences and a history
of changes. Separate secrets and personal records from shareable settings.
A change of provider or computer should be recoverable.

**Preserve continuity.** Installation, upgrades and rollback are features.
Keep shortcuts, settings, pairing relationships and existing work intact.
Make it clear which version is running and what remains to be done.

## A test for the next improvement

Try the invoice again. Can you find the right action without remembering a
brand name? Can you keep a private image local? Can you undo an edit, change a
default and disable the feature? Would you still understand how to maintain it
a year from now?
