# Tic-Tac-Toe

A Windows desktop tic-tac-toe game built as my diploma project. The game lets one player compete against a computer opponent and includes a simple score display, round controls, and animated end-of-game feedback.

## Project overview

The application is a Universal Windows Platform (UWP) project written in C# with its interface defined in XAML. The human player uses **O** and the computer uses **X**. The computer chooses moves with a recursive minimax search, examining possible future moves to select a strong response.

The interface also includes player-name entry, score counters, new-game and reset controls, and animations for wins and draws. Text-to-speech feedback is used for the end-of-round messages.

## Features

- Play tic-tac-toe against a computer opponent
- Computer move selection using minimax
- Detect wins and draws
- Track scores during a session
- Show animated feedback when a round ends
- Adapt the board's cell text size to the window height

## Technology

- C#
- XAML
- Universal Windows Platform (UWP)
- Caliburn.Micro 3.0.3
- Microsoft.NETCore.UniversalWindowsPlatform 5.1.0

## Running the project

This is a legacy UWP project. It was configured for Windows 10 SDK **10.0.17763.0** and uses the older UWP project system. To open it, use a Windows machine with Visual Studio and the UWP development workload installed, including the matching Windows 10 SDK.

1. Open [`TicTacToe.sln`](TicTacToe.sln) in Visual Studio.
2. Restore the NuGet packages if Visual Studio does not do so automatically.
3. Select an available target such as the local machine and build/run the `TicTacToe` project.

The project may need updates to build with current Visual Studio or Windows SDK versions. It targets UWP and is not a .NET cross-platform application.

## Project structure

```text
TicTacToe/
├── TicTacToe.sln
├── README.md
└── TicTacToe/
    ├── MainPage.xaml       # Game interface
    ├── MainPage.xaml.cs    # UI events and round flow
    ├── Model/
    │   ├── Bestmove.cs     # Computer move search and win checks
    │   ├── Board.cs        # Board operations
    │   ├── Cell.cs         # Board coordinate type
    │   └── Winner.cs       # Winner display model
    └── Assets/             # App imagery and game-end animations
```

## Background

This project was created as part of my diploma studies. It was an opportunity to practice C#, desktop interface development with XAML, and the minimax approach to decision-making in a small game.

## License

No license has been specified for this repository. Contact me before reusing or distributing the code.
