# Day 2 – Linux navigation (8 Dec 2026)

## Key folders
| Folder | Purpose |
|---|---|
| / | top of the tree (root) |
| ~ (/home/srinu) | my home folder |
| /etc | settings / config files |
| /var/log | logs |

## Commands I used
| Command | Meaning |
|---|---|
| cd .. / cd / / cd ~ / cd - | up one / top / home / back |
| cat, head, tail, tail -f | read whole / start / end / live |
| less (q to quit) | scroll a long file |
| find ~ -name "*.md" | find files by name |
| grep -i -c "word" file | search inside, ignore case, count |
| cmd1 | cmd2 | pipe: send output to next command |
| > / >> | overwrite / append to a file |
| mv, rmdir, echo | move, remove empty folder, print text |

## Mistakes I fixed
- cd /projects → wrong: absolute path from root. Correct: ~/projects
- mkdir ~lab-day2 → missing / created a folder literally named ~lab-day2
- grep "authentaction" → typo gave 0 results = false "all clear"

## Security lessons
- auth.log records failed and successful sudo logins
- My user is in group adm, so it can read logs (least privilege matters)
- Never push raw logs to GitHub

## In my own words
1. Absolute vs relative path:An absolute path shows the complete location of a file. A relative path shows the file location based on the current directory.
2. Why a typo in a search is dangerous:A typo can make us find the wrong file or miss the correct one. We should always check commands and file names carefully.
3. The most useful command today and why:The pwd command is most useful because it shows my current working directory and helps me understand where I am in Linux