# Windows .NET: Clinic patient ID

Here is a Windows .NET project in C# that handles this case. Matches a patient to their record at the front desk of a clinic.

Front desk capture, one lookup, and the record opens on a match.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Quick start

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

Keep the engine files next to the built executable, or the service can't find them.

Feel free to copy any of this into your own project.
