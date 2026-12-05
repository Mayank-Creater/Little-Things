# Grumpy Cat 🐱 — A Git Post-Commit Hook

Ever committed at 3 AM with a message like "fix"?  
Grumpy Cat is watching. And judging.

## What it does

`Grumpy Cat` is a Git `post-commit` hook that greets you after every commit with a little feline reaction based on:

- **The time** — committing late at night? Grumpy Cat wants you to sleep.
- **The message** — short or lazy messages ("wip", "fix", "test") earn a disappointed stare.
- **Refactors & cleanups** — these get a happy, sparkly cat. ✨
- **Everything else** — a contented cat approves your commit.

## Installation

1. Copy `post-commit` into your repo's `.git/hooks/` directory:

   ```bash
   cp post-commit .git/hooks/post-commit
   ```

2. Make it executable:

   ```bash
   chmod +x .git/hooks/post-commit
   ```

That's it. Commit away — if you dare.

## Example Output

```
     /\_/\   "Really? That's the whole commit message?"
    ( ಠ_ಠ )
     > ^ <
```

## Global Installation

If you want this cute grumpy cat to appear in every repository on your device (you better want), put your hooks in a central folder `~/.git-hooks/` and point Git there.

1. If you have no central hooks folder:
    ```bash
    mkdir ~/.git-hooks
    ```

2. Copy `post-commit` into your global hooks directory:

   ```bash
   cp post-commit ~/.git-hooks/post-commit
   ``` 

3. Make it executable:

   ```bash
   chmod +x ~/.git-hooks/post-commit
   ```

4. Point your Git to the global hooks directory
    ```bash
    git config --global core.hooksPath ~/.git-hooks
    ```

#### _May the cat be with you_