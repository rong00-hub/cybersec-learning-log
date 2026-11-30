# Downloading source code from a web page with curl, then filtering web addresses with grep — 2026-11-30

**Assignment:** Use cURL from your Pwnbox (not the target machine) to obtain the source code of the "https://www.inlanefreight.com" website and filter all unique paths (https://www.somerandomwebsiteexample.com/directory" or "/another/directory") of that domain. Submit the number of these paths as the answer. (HTB Academy, Linux fundamentals).

**What I tried on my own:** First of all, I used my own laptop's terminal because I missed the opportunity of using the pwnbox from the website. I saved the page to a file and tried to filter the links with `grep -Eo`.

**Where I got stuck:**
- I put `<` and `>` outside the quotes. Bash read them as file redirections and gave an error.
- I mixed single and double quotes, left one unclosed, and the terminal showed `>` waiting for more input. Ctrl+C got me out.
- I misread `[...]`: it means "any one character from this set", not "this word". `[^...]` means "any character except these".

**What the guide taught me:** Build the pipeline one stage at a time and read each output before adding the next. Also, the count depends on how you define "path".

**Key concept:** A regex describes a pattern, not a literal text. Quotes protect it from the shell, and a negated set tells `grep` where a match must stop.

**Tools used:** `curl -s`, `grep -Eo`, `sort -u`, `wc -l`.

**Still to understand:** Why `uniq` needs `sort` first, and how to count paths that differ only by a trailing slash.
