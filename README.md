# Wuzzufy Admin

> [!NOTE]
> This is an older personal project, shared publicly as-is and free for anyone to use or learn from. It is no longer updated or maintained, and it does not reflect my current skills or the standard of my professional work, so please do not use it to evaluate me.

A Flutter admin app for the Wuzzufy job listings platform. Admins add jobs, manage job sources (providers) and view usage statistics through the backend's admin API.

## Tech stack
- Flutter / Dart (SDK `>=2.7.0 <3.0.0`, pre null-safety)
- State management: Provider
- Networking: Dio
- `html` and `flutter_widget_from_html` (reading and previewing job pages)

## Features
- Admin login
- Add a job from its URL: the app downloads the page and extracts the title and description using CSS class selectors configured per provider
- Configure per-provider selectors and preview the parsed page content
- List jobs and providers with paging
- Statistics page showing active users in the last day, week and month

## Getting started
This project targets Flutter 2.x.
```bash
flutter pub get
flutter run
```
