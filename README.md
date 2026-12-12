# Club membership check on ID reader .NET

Checks members at the door of a private club. This repo is the ID reader .NET version (C#).

A capture at entry is matched to the member photo; staff get a manual fallback on a miss.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Setup

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

## Related

If you'd rather not wire each step up by hand, FaceOnLive's [idv-agent](https://github.com/faceonlive/idv-agent) packages ID + face + liveness into one flow.

Small PRs welcome. Nothing here is set in stone.
