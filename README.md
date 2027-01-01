# TapBuild example

An Expo app that uses [TapBuild](https://github.com/usama7365/tapbuild). Each pull request gets a comment with a link that
installs that version on an Android phone.

![The comment on a pull request](https://raw.githubusercontent.com/usama7365/tapbuild/main/docs/comment.png)

## See it

| Pull request | What it shows |
| --- | --- |
| [#1](https://github.com/usama7365/tapbuild-example/pull/1) | A build that works: install link, QR code, app size |
| [#2](https://github.com/usama7365/tapbuild-example/pull/2) | A build that fails: the comment says why |

Both stay open on purpose. An install link works for 7 days after its build.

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
