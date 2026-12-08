# Library Member Registration

A two-screen Flutter app that collects a library member's name and email, validates them, and shows a confirmation screen.

Created for PC16 - Mobile Development with Lab, Week 15.

**Author:** Ronin C. Gunday (3.1BSIT)

## Features

- Registration form with Full Name and Email Address fields
- Error messages for a blank name, blank email, or invalid email
- Opens the confirmation screen only when the input is valid
- Passes the data using route arguments
- Back button that returns to the form

## Routes

| Route | Screen | Navigation |
|---|---|---|
| `/` | `FormScreen` | `Navigator.pushNamed()` to the confirmation |
| `/confirmation` | `ConfirmationScreen` | `Navigator.pop()` back to the form |

## How to Run

With the Flutter SDK installed, run these inside the project folder:

```
flutter pub get
flutter run -d chrome
```
