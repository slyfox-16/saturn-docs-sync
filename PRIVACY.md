# Privacy Policy

Last updated: 2026-08-28

`saturn-docs-sync` ("the app") is a personal tool operated by its owner on a
private home server. It is not a hosted service and has no users other than the
person who runs it.

## What the app accesses

The app authenticates to Google Drive using the OAuth scope
`https://www.googleapis.com/auth/drive.file`. That scope grants access only to
files the app itself creates. The app cannot read, list, or modify any other
file in the Google account.

## What the app does with data

- It uploads Markdown documentation files from the operator's own source-code
  repositories into a folder it creates in the operator's own Google Drive.
- It updates those files when their contents change, and removes files it
  previously uploaded that no longer exist in the source.
- It writes a local summary of each run (file counts and timestamps) on the
  machine it runs on.

## What the app does not do

- It does not share, sell, transmit, or disclose data to any third party.
- It does not send data anywhere except to Google Drive, over HTTPS.
- It does not collect analytics or telemetry, and it processes no information
  about anyone other than the operator.
- It has no server component and stores no data outside the operator's own
  machine and Google Drive account.

## Credentials

The OAuth refresh token is stored on the operator's own machine, readable only
by the operator, and is never transmitted anywhere except to Google's token
endpoint. Access can be revoked at any time at
<https://myaccount.google.com/permissions>.

## Retention

Files uploaded by the app remain in the operator's Google Drive until the
operator deletes them. The app keeps no copies elsewhere.

## Contact

Open an issue on this repository:
<https://github.com/slyfox-16/saturn-docs-sync/issues>
