# obsidian-link

A one-file redirect so chat apps that only link http(s) (Telegram) can open notes in Obsidian.

`https://bennett-jacob.github.io/obsidian-link/#vault=notes&file=<url-encoded path>` redirects to `obsidian://open?vault=notes&file=...`.

The note path lives in the URL fragment, which browsers never send to the server, so no note names reach GitHub. Analytics: none.
