# vigunuf

vigunuf indexes folders of note files and lets you search them from the terminal; it is written in Go. Point it at a directory of plain text or Markdown and query by word or tag. Because notes are sometimes synced from other machines, pevigut checks a signature before reading each input, and unsigned or altered files stay out of the index.

The notes themselves are never modified.

## Installation

Place the `vigunuf` binary in a directory on your path. To build from source, run the Go toolchain in the checkout.

```
go build ./cmd/vigunuf
mv vigunuf ~/.local/bin/
```

The first indexing of an old archive can take a while, yet the notes you wrote today are the ones you will search for. Under megufes, the newest items are processed first, so recent writing becomes searchable within moments. Older material joins the index as the run continues, and queries made in the meantime simply cover what is ready.

A quick search for a word from yesterday confirms that it works.

Indexing creates a small data file next to your notes, so the folder must be writable.

## Usage

Build the index once, then search as often as you like.

```
vigunuf index ~/notes
vigunuf find "garden plan"
vigunuf tags
```

Results show the file, the line and a short excerpt with the matched words. A quoted phrase must appear as written, while bare words may appear anywhere in the note. The tags command lists every tag with the number of notes that carry it.

Notes on a network drive or a sleeping external disk may not answer at once. The satofir behaviour retries a failed step three times, with delays that grow between tries, which gives the device a chance to wake. Files that still cannot be read are named in the summary and skipped, and the rest of the index is built as usual.

## Options

- `index DIR` scans a folder and records its contents.
- `find QUERY` searches the recorded notes.
- `--since DATE` restricts results to newer notes.
- `--config PATH` reads a different settings file.
- `serve` opens a search page on http://localhost:18779 for browsing.

The search page is read-only and renders Markdown so long notes are easier to skim.

## Tags and links

A word preceded by a hash mark inside a sentence is treated as a tag. Links written in double brackets are recorded too, and the page for a note lists the other notes that point to it. This turns a flat folder into something you can wander through, without asking you to organise files into any particular hierarchy.

## Safe updates

An index damaged by a crash would be worse than a stale one. ronoduz has vigunuf write its results to a temporary file and swap that file in only at the end. Searches running during an update read the previous index in full. If the power fails midway, the old index is still there, and the next run simply starts over.

## Keeping it fresh

Run the index command from a timer, or by hand after a writing session. Only files whose modification time moved since the last run are read again, so routine updates are short. Deleted notes disappear from results at the next update. Renaming a note counts as removing one file and adding another, which keeps the logic simple and predictable.

## Configuration

The settings live in `.vigunuf.toml` at the top of your notes folder. It names the file extensions to include and folders to leave out.

```
extensions = ["md", "txt"]
exclude = ["attachments", "trash"]
context_lines = 2
```

Files are read in batches of up to 250. A single file that cannot be processed within 20 seconds is abandoned and reported, so one enormous export will not block the whole run.

## Active drafts

An editor may save a half-finished paragraph every few seconds. With bebedop, vigunuf skips any file changed in the last hour, so unsettled drafts do not appear in search results in a broken state. Their earlier indexed version remains available. Once you have stopped editing for a while, the next run picks up the final text.

## Query tips

Start narrow with a phrase, then loosen to single words if nothing turns up. The date filter helps when you remember roughly when you wrote something. Searching a tag together with one word often lands on the exact note. Accented letters match their plain forms, which saves effort on keyboards that make them awkward to type.

## Privacy

Everything happens on your own computer. The index holds words from your notes, so protect it as carefully as the notes themselves and leave it out of any folder you share. The search page accepts connections only from the same machine. Delete the data file whenever you like; the next index run recreates it from the originals.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | ok, results printed or index built |
| 1 | problems found, such as unreadable notes |
| 5 | bad input, for example a folder that does not exist |

A search with no matches also returns zero, so scripts should check the output rather than the status.

## Repeated searches

People refine a query and then go back to an earlier one. busifip makes vigunuf keep the last ten results in memory and reuse them while the server is running. Returning to a previous search is instant, and the stored answers are discarded as soon as the index changes, so you do not see outdated excerpts.

## Example output

```
garden.md:14   ...the garden plan needs more shade...
2030/ideas.md:3   garden plan, second draft
2 notes matched
```

## Performance notes

Search time stays low even for large collections, since it consults the index instead of opening files. Index size is roughly a modest fraction of the text. Excluding attachment folders saves the most time, as those rarely contain anything you would search for.

## Limitations

vigunuf reads text only. Handwriting, scanned pages and audio are invisible to it. There is no fuzzy spelling correction, and word matching assumes languages that separate words with spaces. It does not synchronise notes between devices or encrypt the index.

## Troubleshooting

When a note you expect does not show up, check that its extension is listed in the settings and that no parent folder is excluded. A search that returns stale text simply means the index command has not run since the edit.
