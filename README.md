# Users List with Cubit and BLoC (Flutter)

A Flutter app that loads a list of users from a public API and shows it with
**flutter_bloc**. It handles loading, success and error states, and the user can
retry when something goes wrong.

I made it while following the Flutter course on Stepik (lesson 12, BLoC / Cubit).
I wrote the code myself, and I used AI to understand the pattern and to fix errors.

## Features

- Loads users from `jsonplaceholder.typicode.com/users`
- Loading spinner while the request runs
- List with id, name and email
- Error screen with a **reload** button when there is no internet
- Request timeout of 5 seconds

## How it works

- **Model:** `User` with `fromJson`
- **API:** `UserApi` makes the HTTP request
- **States:** `UserInitial`, `UserLoading`, `UserLoaded`, `UserError`
- **Cubit:** `UserCubit` calls the API and emits states
- **Bloc:** `UserBloc` does the same with an event (`GetUsers`), so I could compare both approaches
- **UI:** `BlocProvider` gives the cubit to the screen, and `BlocBuilder` redraws it for each state

## What I practised

- `flutter_bloc`: `BlocProvider`, `BlocBuilder`, `Cubit`, `Bloc`
- Cubit vs Bloc: methods vs events
- Sealed-style state classes and checking the state with `is`
- HTTP requests, JSON parsing and error handling with `try/catch`
- Using `context.read` to call the cubit from a button
