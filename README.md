# Story-reader

A Windows console app written in C++ for reading and managing your own stories. Add a story by pasting its text, read it page by page with a typewriter-style delay, and pick up where you left off with bookmarks.

## Features

- **User profiles:** log in as a new or returning user. Each user keeps a history of the last 10 stories they read.
- **Add a story:** give it a title, author and genre, then paste the text or use an existing `.txt` file.
- **Read a story:** lines appear one by one, 10 lines per page.
- **Bookmarks:** exit while reading and the app remembers your place for next time.
- **Story info:** view the title, author, genre and bookmark position of any story.
- **Delete a story:** removes the story and its files.
- **Appearance settings:** change text color, background color, font size and reading speed.

## Requirements

- Windows (the app uses `windows.h` and the `cls` command)
- A C++ compiler with C++11 support or newer, such as MinGW g++ or Visual Studio

## Build and run

```
g++ storyreader.cpp -o storyreader -std=c++17
storyreader
```

Run it from the folder where you want your stories saved, because the app stores its files in the current folder.

## How to use

1. Choose **Old User** or **New User** and enter your name.
2. From the main menu, pick **Create a universe** to add a story.
3. Pick **Watch a universe** to read one.

While reading:

| Key | Action |
|-----|--------|
| Enter | Next page |
| `b` + Enter | Previous page |
| `x` + Enter | Save bookmark and exit |

## Files the app creates

| File | Contents |
|------|----------|
| `totaluser.txt` | List of all user names |
| `<name>.txt` | A user's reading history |
| `menuFile.txt` | List of story titles |
| `<title>.txt` | The story text |
| `<title>data.txt` | Title, author and genre |
| `<title>bookmark.txt` | Saved bookmark position |

## Known limitations

- Windows only.
- User names are a single word, with no spaces.
- Story titles are used as file names, so characters Windows doesn't allow in file names (`\ / : * ? " < > |`) can't be used.
