# TapBuild example

An Expo app that uses [TapBuild](https://github.com/usama7365/tapbuild). Each pull request gets a comment with a link that
installs that version on an Android phone.

![The comment on a pull request](https://raw.githubusercontent.com/usama7365/tapbuild/main/docs/comment.png)

## See it

| Pull request | What it shows |
| --- | --- |
| [#1 Greet the user by time of day](https://github.com/usama7365/tapbuild-example/pull/1) | A build that works: install link, QR code, app size |
| [#2 Example of a failed build](https://github.com/usama7365/tapbuild-example/pull/2) | A build that fails: the comment says why |

An install link works for 7 days after its build.

## Why there are three branches

TapBuild writes its comment on pull requests, and an open pull request needs a branch. So the two extra branches are the
demo. They are not forgotten work: they stay open, and are not merged or deleted on purpose.

| Branch | What is in it |
| --- | --- |
| `main` | The app and the two TapBuild workflows. Its builds fill the cache and record the app size that pull requests are compared with |
| [`change-the-title`](https://github.com/usama7365/tapbuild-example/tree/change-the-title) | Pull request #1. The title in `src/app/index.tsx` becomes "Good morning", "Good afternoon" or "Good evening" |
| [`update-a-package`](https://github.com/usama7365/tapbuild-example/tree/update-a-package) | Pull request #2. `package.json` asks for another version of `react-native-screens`, but the lockfile was not updated, so the build fails |

In your own project you need none of this. Work as usual: make a branch, open a pull request, try the app on your phone, merge,
and delete the branch.

## How it was set up

The app is the one that `npx create-expo-app` makes. Then one command added two files to
[.github/workflows](.github/workflows):

```
npx tapbuild init
```

## Run the app

```
npm install
npx expo start
```

## License

MIT
