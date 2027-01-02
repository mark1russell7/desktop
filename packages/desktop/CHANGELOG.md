# Changelog of @mark1russell7/desktop

## 0.1.20

### Patch Changes

- 2901f6a: The release train: the ranges of @mark1russell7/files change to a version outside the old range.

## 0.1.19

### Patch Changes

- cc595b5: The release train: the ranges of @mark1russell7/files change to a version outside the old range.

## 0.1.18

### Patch Changes

- 5582700: The release train: the ranges of @mark1russell7/files change to a version outside the old range.

## 0.1.17

### Patch Changes

- 1b1d2c8: The release train: the ranges of @mark1russell7/files change to a version outside the old range.

## 0.1.16

### Patch Changes

- 7b46f37: The release train: the ranges of @mark1russell7/files change to a version outside the old range.

## 0.1.15

### Patch Changes

- 3bbb957: The release train: the ranges of @mark1russell7/files change to a version outside the old range.

## 0.1.14

### Patch Changes

- Release the files that the current dependencies build. The shipped files differed from npm at the same version, and no code of the package changed (a dependency or tool update).

## 0.1.13

### Patch Changes

- 80807b1: The release train: the ranges of @mark1russell7/files change to a version outside the old range.

## 0.1.12

### Patch Changes

- 1716f1d: The release train: the ranges of @mark1russell7/files change to a version outside the old range.

## 0.1.11

### Patch Changes

- 9726c02: The release train: the ranges of @mark1russell7/files change to a version outside the old range.

## 0.1.10

### Patch Changes

- 10d5bcf: The release train: the ranges of @mark1russell7/files change to a version outside the old range.

## 0.1.9

### Patch Changes

- 1bc0df4: The release train: the ranges of @mark1russell7/files change to a version outside the old range.

## 0.1.8

### Patch Changes

- 195956f: The release train: the ranges of @mark1russell7/files change to a version outside the old range.

## 0.1.7

The release train changes the range of `@mark1russell7/files` to a version outside the old range. The public types do not name @mark1russell7/files.

## 0.1.6

The release train changes the range of `@mark1russell7/files` to a version outside the old range. The public types do not name @mark1russell7/files.

## 0.1.5

The release train changes the range of `@mark1russell7/files` to a version outside the old range. The public types do not name @mark1russell7/files.

## 0.1.4

The release train changes the range of `@mark1russell7/files` to a version outside the old range. The public types do not name @mark1russell7/files.

## 0.1.3

The release train changes the range of `@mark1russell7/files` to a version outside the old range. The public types do not name @mark1russell7/files.

## 0.1.2

The release train changes the range of `@mark1russell7/files` to a version outside the old range. The public types do not name @mark1russell7/files.

## 0.1.1

- `pageHandler` serves the bytes of a reader that gives a view of a `SharedArrayBuffer`. Before, the `Response` refused that body, and the handler threw. Now the handler copies such a view. A view of an `ArrayBuffer` stays as it is.

## 0.1.0

The first version. The code comes from the app pairrank (`packages/desktop/src/index.ts` and `packages/desktop/src/main.ts`).

- `windowOptions`, `siteViewPreferences` and `captureWindowOptions` give windows and views with a sandbox and context isolation.
- `showWhenReady` shows a window at its first paint, or after a time limit.
- `CONTENT_SECURITY_POLICY`, `PAGE_SCHEME_PRIVILEGES`, `pageFile`, `pageHandler` and `pageUrlOf` serve the page under `app://page/`.
- `allowsNavigation`, `allowsSiteNavigation`, `restrictNavigation`, `denyWindows` and `refuseWebviews` are the rules of navigation.
- `refusePermissions` and `refuseDownloads` are the rules of a session.
- `failureOf` and `NET_ERRORS` give the reason of a failed load.
- `isMessage` and `allowsSender` check an IPC message.
- `returnsKeys` gives the keys back to the app from a view of a site.

Runtime dependencies: `@mark1russell7/files`. Peer dependency: `electron`, for its types only.
