# Lemmaland downloads

Files the [Lemmaland](https://heavisidetechnologies.com/) app downloads when it is installed
outside Google Play.

`lemmaland-mathlib-*.zip` (in Releases) is the compiled course library the app's Mathlib
courses run on: [Mathlib](https://github.com/leanprover-community/mathlib4),
[Batteries](https://github.com/leanprover-community/batteries),
[Aesop](https://github.com/leanprover-community/aesop) and Lean's own library, built for
the app. All are Apache License 2.0. The app checks each download against a SHA-256 built
into it, and the file name carries the start of that hash.
