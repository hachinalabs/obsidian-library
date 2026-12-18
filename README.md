# Library for Obsidian

Turn a folder of PDFs into a bookshelf inside Obsidian: covers, shelves, a reader with highlights, notes and bookmarks, and reading progress.

![The shelf](preview.png)

I didn't write the code. I asked Claude to make it. Video: *link coming*

## Download

Get **Library.zip** from [Releases](../../releases/latest). It is an empty library, with no books in it.

## Start

1. Extract the zip. You get a folder called `Library`.
2. Install [Obsidian](https://obsidian.md) (free, version 1.9 or newer).
3. In Obsidian, click **Open** next to **Open folder as vault** and choose the `Library` folder.
4. Obsidian asks if you trust the author. The reader is a plugin, so it only runs if you allow it.
5. Click **Library** on the left, then **+ Add book**. Choose one PDF or many.

## What it does

- **Shelf:** every book gets a cover and sits on a shelf. The shelf is an Obsidian Bases view of your book notes.
- **Reader:** read the PDF inside Obsidian. Highlight in four colours, write notes, add a bookmark, search inside the book (Ctrl+F).
- **Highlights page:** all highlights from all books on one page.
- **Continue reading:** opens the book on the page where you stopped.
- **Reading stats:** pages today, day streak, books finished this year, star ratings and short reviews.
- **Shelf styles:** Classic Wood, Dark Library, White Modern and Night Neon, plus an optional Christmas decoration. The wooden look is a CSS snippet you can turn off.
- **Scanned books:** "Recognize text" reads scanned pages (Windows only).

## Optional: let an AI assistant sort your books

Open the folder in Claude Code, or another assistant that can read files, and say **"I added books"**. It reads the first pages, fills in the authors and puts each book on a shelf. You can also do this by hand.

You can ask questions about your books too, for example *"Which of my books talks about leadership, and on which page?"* The answer links to the page.

The rules the assistant follows are in `AGENTS.md`, in normal sentences. Change them if you like.

## Privacy

- The reader plugin does not go online. Your books stay in this folder.
- When you ask an AI assistant, the passages it reads are sent to the company that runs it.
- The plugin code is in `.obsidian/plugins/library-reader/main.js`. Read it, or ask an AI assistant to check it for you.
- Only add books you are allowed to have.

## Good to know

- Desktop only. Tested on Windows.
- Without the plugin, the shelf still works; PDFs then open in Obsidian's normal viewer.
- To back up, copy the whole folder.

## License

MIT © 2026 hachinalabs. See [LICENSE](LICENSE).

Not affiliated with Obsidian or Anthropic.
