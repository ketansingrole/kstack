# Global instructions

## Contributing to repositories I don't own

When the work is for a repository I don't own (an upstream open-source project), never open a
pull request, not even a draft. Push the branch to my fork and reply with a GitHub compare link
that opens the pull request form already filled in, so I can review the title, body and changes
and click "Create pull request" myself:

https://github.com/<upstream-owner>/<repo>/compare/<base>...<my-username>:<my-fork>:<branch>?expand=1&title=<title>&body=<body>

- `expand=1` opens the form; `title` and `body` fill it. URL-encode both (spaces as %20,
  newlines as %0A, and so on).
- Write the body as the PR description, following the repo's pull request template if it has one.
- Use three dots, so the diff shows only what the branch adds.
- If the body is too long for a URL (over about 6,000 characters encoded), give the link with the
  title only and put the body in the reply for me to paste.

For my own repositories, follow that repository's instructions.
