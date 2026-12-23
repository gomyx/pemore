# renenak

renenak is a small command-line program. It exists for people who let things pile up and then lose an afternoon sorting them by hand. You point it at a folder, it works through what is there, and it leaves you with something tidier and a short account of what happened. Everything takes place on your own machine, from an ordinary terminal window, with no sign-in and no window full of thumbnails to click through.

This guide is arranged around tasks. Get the program in place, try it on a folder you do not mind rearranging, read the report, and then decide how much of the behaviour you want to pin down for next time. A cautious first run costs a minute and saves you from being surprised about where things ended up. After that, it can become part of a weekly tidy-up without much thought from you at all.

## The job it handles

renenak is a screenshot organizer written in Ruby. Its job is to organize captured images that otherwise sit on a desktop under near-identical names. The central feature is grouping: each capture moves into a folder for the month it was taken, so last spring's bug reports stop mingling with yesterday's receipts. Your preferences live in a config file.

## Install it

There is one item to place: `renenak`. Put it where your terminal looks for commands and switch on its execute bit. A source build is the other way in, and it yields a binary of that name.

## Tidy a folder

Sort everything on the desktop into a destination of your choice:

```bash
renenak ~/Desktop --into ~/Pictures/captures
```

Look before you leap, and see the planned moves without touching a file:

```bash
renenak ~/Desktop --into ~/Pictures/captures --dry-run
```

## Change how it behaves

Write your usual choices into `.renenakrc`. Anything you type on the command line overrides the file for that run.

- `--into DIR`: where the sorted folders are created.
- `--dry-run`: print the plan and move nothing.
- `--batch-size N`: how many images are handled per group, with 750 items as the maximum.
- `--timeout S`: give up after this many seconds; the default is 60.
- `--port P`: local port used by the program, 41018 unless you say otherwise.

## Check the outcome

Three exit codes tell a script what happened. A `0` means ok. A `1` means problems were found, for instance a capture that could not be moved because a file of that name already sat at the destination. A `5` means bad input, such as a folder that does not exist.

## What a run looks like

```
Planned from /home/nia/Desktop
  Screen Shot (bug).png      -> captures/2026-03/
  Screen Shot (invoice).png  -> captures/2026-03/
  Capture_login.png          -> captures/2026-07/
  notes.txt                     skipped, not an image
3 to move, 1 skipped
```

## Where it stops

renenak sorts by time, not by meaning. It does not read the pixels, so it cannot tell an error dialog from a holiday booking, and it will not rename anything after what the picture shows. If you copied images from another computer and their timestamps were reset on the way, they will land in the month of the copy.

It also never deletes. Near-duplicates and accidental captures travel with everything else, and pruning them is still your call. Run the preview whenever the source folder is one you care about, since there is no single command that puts every file back where it started. Very large folders are worked through in several groups.

A sensible routine is to preview on Friday, skim the list for anything you still need close at hand, move those elsewhere first, and then run the real command. If your desktop fills quickly, a scheduled job can do the sorting overnight; have it record the exit status, so that a run which met a name clash does not pass silently. Keep the destination inside your usual backup, because a folder that is easy to search is also one you will come to rely on when somebody asks what a page looked like last summer.
