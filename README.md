# grillme

A Claude Code skill that interviews you before it builds anything.

Type `/grillme` and a task. Claude reads your project, then asks one multiple-choice question at a time until no important decision is left to guesswork. It shows you a summary and starts work only when you say yes.

## Install

```
npx skills add Aagambot/grill-me_claudecode -g
```

Leave off `-g` to install it for the current project only. If `/grillme` doesn't appear in the menu, start a new Claude Code session.

## Use

```
/grillme Add per-user rate limiting to the bookmarks API
```

A question looks something like this:

```
How should reads and writes count toward a user's limit?

1. Separate limits (Recommended)
   A script stuck adding bookmarks can't stop the same user from viewing them.
2. One shared limit
   Simplest to explain, but heavy use of one route blocks the other.
3. Only limit writes
   Reads stay unlimited, so a client polling in a loop is not stopped.
4. Other
   Type your own answer.
```

## How it behaves

- **Looks things up first.** It doesn't ask what your code can answer.
- **Asks one question at a time.** Each has two to four options, with the recommended one first, and you can always type your own answer.
- **Follows up.** Vague or conflicting answers lead to another question.
- **Lets you skip ahead.** Say "you decide" to accept its recommendation, or "just build it" to end the questions.
- **Confirms before building.** The last question shows the decisions, what is out of scope, and the small defaults it will use.

It runs only when you type `/grillme`. It is written for Claude Code's question picker; without the picker, it is told to fall back to numbered lists.

## Credits

Inspired by the [`/grill-me` command in Google Antigravity](https://antigravity.google/docs/commands/grill-me/) and [Matt Pocock's `grill-me` skill](https://github.com/mattpocock/skills). This is an independent project, not affiliated with either.

## License

[MIT](LICENSE)
