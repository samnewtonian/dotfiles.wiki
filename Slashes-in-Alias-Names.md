# Why Use Slashes in Alias Names?

## tl;dr

### Clojure does it, Rich Hickey is BFDL

```clojure
user> (ns deepthought)
nil
deepthought> (require '[dt.core :as dt])
nil
deepthought> (defn answer-it [what] (dt/long-important-computation what))
#'deepthought/answer-it
deepthought> (in-ns 'user)
#namespace[user]
user> (require '[deepthought])
nil
user> (deepthought/answer-it "you know, everything, or whatever")
42




just kidding it's 420 🥬
nil
```

![rich hickey in a heart locket (animated)](https://github.com/user-attachments/assets/6262ebeb-c869-44e6-bb40-02cb0a4b149a)

## Long Answer I Spent Too Much Time On

The forward slash is a standard namespace separator, including on the web. The "path" in a URL used to map to a literal filesystem path, but it can now also express a hierarchical grouping of modules or API endpoints. A filesystem path *itself* can be thought of as a way to namespace same-named files.

```text
~/notes/subject/v1/diatribe.md
~/notes/subject/v2/diatribe.md
```

This is very nice when working with many archives of the same folder and similar sets of numerous files; they don't all need `name_vN`. The desktop metaphor with GUIs can hide this structure a bit but it's plain when shown in a list.

POSIX reserves the slash as a filesystem path separator for maximum portability, but **Zsh** allows them in alias names, so using them for command namespacing similar to Clojure or URLs feels natural.

```zsh
alias g/pl='git pull'
alias g/fe='git fetch'
# -D force deletes the branch; make this harder to type
alias git/BD='git branch -D'
...
```

Zsh also allows slashes in function names:

```zsh
$ function git/piper { git "$@" --color=always; }
$ alias git/piper  # Zsh prints nothing if the alias doesn't exist
$ git/piper log --oneline | head -1
1a293a0 Merge branch 'newmodules'
```

### Compatibility in different shells

Here's a **fun** table:

| Shell | Slash in function name | Slash in alias |
|-------|----------------------|----------------|
| Zsh | Allowed and callable | Work |
| Bash (`bash`) | Allowed and callable | Don't work |
| Bash (`sh`) | Allowed but **uncallable** | Don't work |
| Dash | Don't work | Work |

<sup>(get it? like **fun**ction?)</sup>

Bash in `sh` mode is particularly bad since the definition succeeds(?) but calling fails:

```sh
sh-5.3$ sh --version
GNU bash, version 5.3.9(1)-release (x86_64-pc-linux-gnu)
Copyright (C) 2025 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>

This is free software; you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
sh-5.3$ git/piper() { git "$@" --color=always; }
sh-5.3$ git/piper
sh: git/piper: No such file or directory
```

Dash, nominally the strictest, allows slashes in alias names:

```sh
$ git/piper() { git "$@" --color=always; }
dash: 1: Syntax error: Bad function name
$ alias git/piper
alias: git/piper not found
$ git/piper
dash: 2: git/piper: not found
$ _git_piper() { git "$@" --color=always; }
$ alias git/piper='_git_piper'
$ git/piper
unknown option: --color=always
usage: git ...
```

### Indirection 👑

Because of all this, I use POSIX syntax with underscores for function names and map an alias onto the function:

```zsh
# Define the function with underscores (POSIX, portable)
_git_piper() { git "$@" --color=always; }
_du_sort() { du -d 1 -h "$@" | sort -hr; }

# Map a slash-namespaced alias to it in zsh
alias g/ba='_git_piper branch -a | cat'
alias g/lo='_git_piper log --oneline --decorate | head -10'
alias du/so='_du_sort'
```

**Indirection is always king**—POSIX functions can be imported into any shell, and aliases can be named whatever the shell allows.

### Dot Notation for Deeper Hierarchies

Zsh also allows dots in aliases, so if the alias hierarchy gets large, I may do something like this:

```zsh
alias git.log/graph='git log --oneline --graph --all'
alias git.log/detailed='git log --stat --patch'
alias git.branch/clean='git branch --merged | grep -v "\*" | xargs git branch -d'
```

Clean namespacing without shadowing the real commands. This is *also* in line with Clojure and URLs:

```sh
# REST API for grabbing IP and HTTP info

$ alias curln="curl -sw '\n'"  # Adds a newline and suppresses transfer info
$ curln ifconfig.me/ip
169.254.4.20
$ curln ifconfig.me/ua
curl/8.7.1  # Incidentally, User Agent strings also use slashes,
            # as does HTTP versioning (HTTP/1.1, HTTP/3)
```

```clojure
user> (require '[clojure.string])
nil
user> (clojure.string/upper-case "bfdl")
"BFDL"
user> (require '[clojure.string :as clj.str])  ; Usually just `str` but still works
nil
user> (clj.str/blank? "/bin/zsh")
false
```

## Conclusion

Zsh is good, slashes and dots for namespacing are good, Clojure(Script) and the 🗺️ Ｗｉｄｅ 🕸️ are good, use good things.