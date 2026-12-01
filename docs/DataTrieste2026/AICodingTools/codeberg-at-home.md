# Keep your work in sync with Codeberg, with OpenCode

For you to do at home, after the school. Written 2026-11-11. We did not have time to do this in class.

You do not type git commands. You tell OpenCode what you want, read the command it proposes, and allow it. The only things you do yourself are the steps on the Codeberg website.

You need: your project folder, opened in OpenCode (`opencode` in the folder), with at least one commit from the git part of the lesson. Ask the tool to check:

```
Is this folder a git repository? Show me the last three commits.
Do not change anything.
```

Codeberg (https://codeberg.org) is a free service for git repositories, run by a non-profit. It is one example. Git works the same way with any other remote.

## Why we use an SSH key

When the tool runs `git push`, it cannot type a password for you, and you must never give it one. With an SSH key, your computer proves who you are without a password, so the tool can push and you keep your secrets to yourself. (Passwords and access tokens also work on Codeberg, but then git stops and waits for you to type, which does not fit this way of working.)

The key has two halves. The **public** half (file ending in `.pub`) goes to Codeberg. The **private** half stays on your computer. Never paste the private half anywhere, and never into a prompt.

## 1. Make an account (website)

1. Go to https://codeberg.org and choose Register.
2. Choose a user name, enter your email and a password you do not use anywhere else.
3. Click the link in the confirmation email. Without it you cannot push.

## 2. Make an empty repository (website)

1. Click the **+** menu (top right), then New Repository.
2. Give it a name, for example `shell-lesson`. Use letters, numbers and hyphens, no spaces.
3. Choose Private if the work is not ready to be public.
4. Do **not** tick "Initialize repository" (no README, no license, no .gitignore). It must be empty, because your computer already has the history.
5. Click Create Repository.

Keep the page open. It shows the SSH address, which looks like `git@codeberg.org:YOURNAME/shell-lesson.git`.

## 3. Make an SSH key (OpenCode)

Ask the tool to check first:

```
Do I already have an SSH key in ~/.ssh? List the file names only.
Do not show the content of any file.
```

If you see a file such as `id_ed25519` and `id_ed25519.pub`, you have a key: go to step 4. If not:

```
Make an SSH key of type ed25519 in ~/.ssh/id_ed25519.
Use an empty passphrase, because you cannot type one for me.
Show me the command before you run it. Do not show the private key.
```

An empty passphrase is acceptable on your own laptop with a locked screen and disk encryption. On a shared computer, make the key yourself in a normal terminal with a passphrase instead, and ask your teacher how to use `ssh-agent`.

## 4. Give Codeberg the public key

1. Ask the tool to show only the public half:

```
Show me the content of ~/.ssh/id_ed25519.pub and nothing else.
```

2. Copy the whole line. It starts with `ssh-ed25519`.
3. On Codeberg (website): profile menu, Settings, SSH / GPG Keys, Add Key. Paste the line, give it a name (for example `laptop`), save.

If the tool is about to show or open `id_ed25519` (the file **without** `.pub`), say no.

## 5. Test the connection (OpenCode)

```
Test my SSH connection to Codeberg with ssh -T git@codeberg.org.
```

The first time, ssh asks if you trust the server. Compare the fingerprint with the one in Codeberg's documentation, then answer `yes` in your own terminal if the tool cannot. A message that greets you by your user name means it works.

## 6. Connect the folder and send your commits (OpenCode)

Use your own user name and repository name:

```
Add git@codeberg.org:YOURNAME/shell-lesson.git as a remote called origin.
Then show me the remotes.
```

```
Check the name of my branch. If it is called master, rename it to main.
Then push my commits to origin and set it as the default for this branch.
Show me each command before you run it.
```

Reload the repository page on Codeberg. Your files and your commit messages are there.

## 7. The daily routine (OpenCode)

When you finish a piece of work:

```
Show me what changed since the last commit.
Do not change anything.
```

```
Commit these changes with a short message that says what I did.
Then push to origin.
```

When you start on another computer, or after a collaborator pushed:

```
Get the new commits from origin. Show me what came in.
```

To get your work on a new computer for the first time (after step 3 to 5 on that computer):

```
Make a copy of git@codeberg.org:YOURNAME/shell-lesson.git in a folder
called shell-lesson. Then show me the last three commits.
```

Rule of thumb: pull before you start, push when you stop. If a push is refused because the remote has commits you do not have, ask the tool to get them first, then push again.

## 8. Keep secrets out

Before you ask the tool to commit, check:

```
List the files you are about to commit. Do any of them look like a key,
a token or a password? Do not commit them.
```

* Never commit keys, tokens or passwords. A key file such as `.sords-key` lives in your home folder, not in the project. If a file must stay in the folder, ask the tool to add it to `.gitignore` before the first commit.
* A public repository is public to everyone. Old commits keep a secret even after you delete the file, so if one slips in, change the secret.
* Large data files do not belong in git. Ask the tool how to ignore them.
* Always read the command before you allow it. Say no to anything that touches the private key, or runs `git push --force`.

## 9. If something goes wrong

Paste the error message into OpenCode and ask:

```
This error appeared. Explain what it means in simple words, and suggest
a fix. Do not run anything yet.
```

Common ones:

| Message | What it means |
|---|---|
| `Permission denied (publickey)` | Codeberg does not know your key, or ssh uses another key. Repeat step 4 and 5 |
| `fatal: not a git repository` | You started OpenCode in the wrong folder |
| `remote origin already exists` | The remote was added twice. Ask the tool to change its address |
| `src refspec main does not match any` | No commit yet, or the branch is called `master` |
| `rejected ... fetch first` | The remote has commits you do not have. Get them first, then push |
