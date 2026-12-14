Rybbit Flutter SDK sends data from Flutter applications to Rybbit Analytics. On a website a script in the page does this, but a mobile app has no page. The library is for developers who want to see their website and app in the same dashboard, on their own server or in Rybbit Cloud.

## What it tracks

- Screen views, automatically once its observer is added to the navigator.
- Framework errors and uncaught exceptions with a stack trace.
- Custom events and typed methods in the style of GA4, for example for a purchase, a login or a form.
- Launches of the app and its moves to the background and back.
- The signed-in user with traits such as a plan.

## What it handles beyond the web

Events that cannot be sent without a signal stay in a queue on the disk. By default it holds at most 1,000 events for seven days. The device has a permanent identifier, so one person is not counted several times after changing networks. The identifier does not survive reinstalling the app.

## What it needs and how to start

Flutter 3.10, Dart 3.0 and a Rybbit server. It runs on Android, iOS, macOS, Windows, Linux and the web.

```sh
flutter pub add rybbit_flutter_sdk
```

The licence is GPL-3.0, which matters for applications with closed source. Examples for navigation, shops and testing are on [GitHub](https://github.com/nks-hub/rybbit-flutter-sdk).
