# WindowLift

![Project preview](docs/project-preview.webp)

Actual application settings rendered in an isolated Windows WPF session.

Keep oversized Windows dialogs usable by adjusting their **vertical position and height only**. Requires Windows 10/11 and .NET 10 SDK for development; the self-contained x64 build is available from [Actions](https://github.com/ChrisTorng/WindowLift/actions).

```powershell
dotnet run --project .\src\WindowLift.App
```

Monitoring starts automatically using native window events. Options:

- **Allow over the taskbar**: use full monitor height; adjusted window is topmost only while focused.
- **Lift the title bar**: allow nearly one title-bar height above the screen.
- **Shrink the window height**: resize to fit the selected boundary.

Neither horizontal position nor width changes. Only visible, non-maximized top-level windows are considered; rejected window geometry is not retried until movement or an option change. Elevated applications may require matching integrity level.

```powershell
dotnet run --project .\tests\WindowLift.Core.SmokeTests
```

Physical Windows dialog behavior still needs checking for each application. [MIT License](LICENSE).
