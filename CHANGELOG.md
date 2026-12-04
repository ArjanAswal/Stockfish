## [0.0.1] - 26 May 2021

* Initial release.

## [0.0.2] - 26 May 2021

* Update Documentation.

## [0.0.3] - 26 May 2021

* Update Documentation.

## [0.0.4] - 26 May 2021

* Upgrade ffi

## [0.1.0] - 27 May 2021

* Fix crash on iOS devices

## [1.0.0] - 21 October 2021

* Update to Stockfish 14

## [1.1.1] - 27 March 2023

* Update to Stockfish 15

## [1.2.0] - 1 April 2023

* Update example app and dependencies

## [1.3.0] - 18 April 2023

* Improve performance for both iOS and Android devices
* Update to Stockfish 15.1
* Change license to GPL

## [1.4.0] - 8 June 2023

* Bug fixes and improvements

## [1.5.0] - 17 April 2024

* Update to Stockfish 16.1

## [1.6.0] - 18 April 2024

* Switch to Stockfish 16 for smaller app size

## [1.7.0] - 24 February 2025

* Update to Stockfish 17

## [1.7.1] - 18 March 2025

* Fix Stockfish 17 release

## [1.7.2] - 4 December 2025

* Added support for 16 KB memory page sizes

## [1.8.0] - 2 February 2026

* Update to Stockfish 18

## [1.8.1] - 3 February 2026

* Fix Stockfish 18 release

## [1.9.0] - 30 November 2026

* Update to Stockfish 19
* A command Stockfish 19 refuses no longer ends the app: the engine runs in
  the app's process, where its `std::exit(1)` closed the whole app. It still
  prints `info string CRITICAL ERROR: ...`, then answers `go` with
  `bestmove (none)` until the next valid `position`
* Include the upstream fix for deep recursion after sf_19
  (official-stockfish/Stockfish@1548538, #7156): the released engine could
  stop printing for minutes on some positions
