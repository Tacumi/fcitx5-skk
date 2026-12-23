# Reproduce clipboard paste during SKK dictionary registration

These two commits work together. The libskk change exposes the active dictionary registration buffer. The Fcitx5-SKK change uses it to replace the pending candidate with clipboard text on Ctrl+Y.

| Repository | Tested commit |
| --- | --- |
| [Tacumi/libskk](https://github.com/Tacumi/libskk/tree/prep/dictionary-registration-paste) | [`f02e21b`](https://github.com/Tacumi/libskk/commit/f02e21bf554c3fdef7a03a2a756156ec66a3f0bd) |
| [Tacumi/fcitx5-skk](https://github.com/Tacumi/fcitx5-skk/tree/prep/dictionary-registration-paste) | [`b5f2469`](https://github.com/Tacumi/fcitx5-skk/commit/b5f24697f6f04bf15d3db6bcc5dc84793c503aaa) |

## Build and test

Run these commands in an empty working directory. Install the usual build dependencies for [libskk](https://github.com/ueno/libskk) and [Fcitx5-SKK](https://github.com/fcitx/fcitx5-skk), including the Fcitx Clipboard and TestFrontend modules. The commands install libskk into a prefix in the working directory and run Fcitx with its test frontend and a temporary test dictionary.

```sh
git clone --branch prep/dictionary-registration-paste https://github.com/Tacumi/libskk.git
git -C libskk checkout --detach f02e21bf554c3fdef7a03a2a756156ec66a3f0bd
git clone --branch prep/dictionary-registration-paste https://github.com/Tacumi/fcitx5-skk.git
git -C fcitx5-skk checkout --detach b5f24697f6f04bf15d3db6bcc5dc84793c503aaa

skk_prefix="$PWD/local-install"
meson setup libskk-build libskk --prefix "$skk_prefix" --libdir lib -Ddocs=disabled
meson test -C libskk-build --print-errorlogs --num-processes 1
meson install -C libskk-build

PKG_CONFIG_PATH="$skk_prefix/lib/pkgconfig" \
  cmake -S fcitx5-skk -B fcitx5-skk-build -G Ninja -DENABLE_QT=OFF -DENABLE_TEST=ON
cmake --build fcitx5-skk-build
LIBSKK_DATA_PATH="$skk_prefix/share/libskk" LD_LIBRARY_PATH="$skk_prefix/lib" \
  ctest --test-dir fcitx5-skk-build --output-on-failure
```

The Fcitx test begins a dictionary registration, types an initial candidate, and supplies `貼り付け/試験;😀` through the clipboard module. Ctrl+Y replaces the pending text. Enter confirms it, and a fresh dictionary read returns the same candidate. The test also checks that Ctrl+Y passes through outside registration.

Tested with Fcitx 5.1.25. All eight libskk test suites and the Fcitx5-SKK integration test passed.

## Upstream changes

Each `prep/dictionary-registration-paste` branch contains one proposed change for its own upstream. Review the [libskk diff](https://github.com/ueno/libskk/compare/master...Tacumi:prep/dictionary-registration-paste) and the [Fcitx5-SKK diff](https://github.com/fcitx/fcitx5-skk/compare/master...Tacumi:prep/dictionary-registration-paste) separately. The Fcitx5-SKK change depends on the proposed libskk API.

The prototype uses the most recent text captured by Fcitx's clipboard module. Clearing the clipboard or copying an image can leave older text in that history. Emoji registration requires a UTF-8 user dictionary. Reporting save failures for legacy encodings still needs work.
