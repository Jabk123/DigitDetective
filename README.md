# Digit Detective

Digit Detective is a single-player number-logic game built with .NET MAUI. Each round challenges you to crack a randomly generated three-digit code using clues about which digits are correct and where they belong.

## How to play

1. Start a new case and press **Start Game**.
2. Enter a three-digit guess using the keypad. Digits in a guess must be different.
3. Submit the guess and use the feedback to refine your next attempt:
   - **Hit**: a digit is correct and in the correct position.
   - **Match**: a digit is in the secret code but in a different position.
4. Keep guessing until you solve the code, or give up to reveal it.

Secret codes contain three different digits, and the first digit is never zero. There is no guess limit. You can use up to two hints per round; each hint reveals one position. The timer can be paused, and the game pauses automatically when the app is deactivated.

## Features

- Guess history with hit and match feedback.
- Round timer, pause/resume controls, and optional hints.
- Local statistics, including win rate, current streak, best guesses, and best time.
- Optional background music using an audio file from your device, with an in-game mute control.
- Haptic feedback on supported devices.
- Local-only player entry and game history. No account or server connection is required.

Game results and preferences are stored on the device. Clearing game history from Settings deletes the saved results on that device.

## Built with

- C# and .NET 8
- .NET MAUI and XAML
- SQLite (`sqlite-net-pcl`) for game history
- Plugin.Maui.Audio for optional music playback

## Supported targets

The project targets Android, iOS, and Mac Catalyst. It also includes a Windows target when building on Windows. The Tizen target is currently disabled in the project file.

## Getting started

### Requirements

- .NET 8 SDK with the .NET MAUI workload installed.
- Visual Studio 2022 with the .NET MAUI workload, or the relevant .NET MAUI tooling for your development platform.
- A platform SDK/emulator for the target you want to run.

Apple platform builds (iOS and Mac Catalyst) require macOS and the Apple development toolchain.

### Restore and build

From the project directory:

```powershell
dotnet workload install maui
dotnet restore DigitDetective.sln
```

Build for Android:

```powershell
dotnet build DigitDetective.csproj -f net8.0-android
```

On Windows, build for Windows:

```powershell
dotnet build DigitDetective.csproj -f net8.0-windows10.0.19041.0
```

You can also open `DigitDetective.sln` in Visual Studio, select an installed emulator or device, and run the app from there.

## Project layout

- `Views/` — game, statistics, settings, and entry screens.
- `Services/` — game rules, local game storage, music, feedback, and related services.
- `Resources/` — images, fonts, styles, and splash screen assets.
- `Platforms/` — platform-specific application entry points and configuration.

