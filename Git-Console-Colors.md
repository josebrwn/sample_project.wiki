If you work on a Windows laptop and use Git in the DOS console you might have some trouble reading its output because the default RGB colors are very dim. Here's a way to make them brighter.

Find the file `./.git/config` in your repository, and at the end add this:

```
[color]
  ui = auto
[color "status"]
  changed = red bold
  untracked = blue bold
  added = green bold
  header = white normal dim
[color "branch"]
  current = yellow reverse
  local = yellow bold
  remote = green bold
[color "diff"]
  meta = yellow bold
  frag = magenta bold
  old = red bold
  new = green bold
```

Now when you try `git status` or `git diff` or `git branch -a` etc., you should have much better luck reading it!
