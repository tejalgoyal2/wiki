---
title: Dart
aliases: [dart-lang]
type: concept
track: backend
description: A typed, garbage-collected language from Google, best known as the language of the Flutter UI toolkit.
depth: solid
sources:
  - https://dart.dev/language
  - https://dart.dev/language/async
  - https://dart.dev/language/isolates
created: 2026-11-28
updated: 2026-11-28
---

**Dart** is a general-purpose language with static types and garbage collection. Most developers meet it through
Flutter, a toolkit that builds mobile, web and desktop apps from one code base. Job posts that list Dart almost always
mean Flutter work.

## How it works

Dart is **sound null safe**: a type such as `String` can never hold `null`, and `String?` says it may. The compiler
checks this, so a whole class of null errors is caught before the program runs.

Dart can run two ways. In development it runs on a virtual machine with hot reload, which swaps changed code into a
running app in under a second. For release it compiles ahead of time to native machine code, or to JavaScript or
WebAssembly for the browser.

Concurrency looks familiar if you know the [[event-loop|event loop]]. Each Dart isolate has one thread, an event queue
and a microtask queue. `Future` is the counterpart of a [[promise|promise]], and `async` and `await` work as in
[[async-await|JavaScript]]. Isolates do not share memory: they talk by passing messages, which avoids the data races
of shared-memory [[thread|threads]]. For CPU-heavy work you start another isolate.

## Example

```dart
Future<int> slowSquare(int n) async {
  await Future.delayed(Duration(milliseconds: 100));
  return n * n;
}

void main() async {
  int? maybe;                       // nullable: allowed to be null
  print(maybe ?? 0);                // 0
  print(await slowSquare(4));       // 16
}
```

## Traps

- **Heavy work on the main isolate.** In a Flutter app it freezes the screen, as a long task freezes a browser tab.
- **Too many `!` operators.** `value!` tells the compiler "trust me", and throws at run time if you were wrong.
- **Assuming a big ecosystem for servers.** Dart is strong for UI; backends in Dart exist but are less common.

## Related

The same single-thread, queue-and-await model as [[event-loop|the JavaScript event loop]].

## Check yourself

> [!question]- Why do Dart isolates not need locks the way threads sharing memory do?
> They share no memory. Each isolate has its own heap and exchanges messages, so two isolates cannot write the same
> variable at the same time.

> [!question]- What does the `?` in `String? name` change?
> It makes the type nullable. Without it the compiler rejects any path where `name` could be null.
