# saturn-docs-sync

A personal, self-hosted job that mirrors Markdown documentation from its
operator's own Git repositories into that same person's own Google Drive folder,
so an AI assistant with a Drive connector can read current project docs.

It is a single-user tool running on a private home server. There is no hosted
service, no sign-up, and no users other than the person who runs it. This
repository exists to provide the homepage and privacy policy that Google
requires for an OAuth client.

## What it does

- Reads Markdown files from local checkouts of the operator's own repositories.
- Uploads them into a folder the app itself creates in the operator's Drive.
- Updates files whose contents changed, and removes files it previously
  uploaded that no longer exist in the source.

## Scope

The app requests only `https://www.googleapis.com/auth/drive.file`, which grants
per-file access to files the app itself creates. It cannot read, list, or modify
anything else in the Drive account.

See [PRIVACY.md](PRIVACY.md).
