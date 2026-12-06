# xkiss 1.032 (1993/12/15)

**xkiss** is a KISekae Set system (KISS) viewer for the X Window System, written in pure Xlib (`PC98 kiss 2.24c` compatible).  
This repository preserves the original source code, documentation, and build files of the final release (`ver. 1.032`, December 15, 1993) by the original author.

**xkiss** は、X Window System 上で動作する着せ替えセットシステム（KISekae Set system / KISS）のビューアです（PC98版 `kiss 2.24c` 互換）。  
本リポジトリは、作者本人によって保存されていた最終バージョン（`ver. 1.032` / 1993年12月15日付）のオリジナルソースコード・ドキュメント・ビルドファイル一式を当時のままアーカイブしたものです。

---

## Author / 作者
* **でーてー (DEN0087)**

---

## Historical Background & Development Story / 開発の経緯とエピソード

### 1. From `olkiss` (OpenLook) to `xkiss` (Pure Xlib)
In 1993, `xkiss` began as **`olkiss`**, an application built for OpenWindows (OPEN LOOK) on a **Sun SPARCstation IPX** (SunOS 4.1.2 / X11R5) in a university laboratory in Japan.

However, a friend in an adjacent laboratory was using an older **monochrome workstation terminal (such as SONY NEWS)** that did not support OpenWindows and had a 1-bit black-and-white display. Responding to his repeated requests and complaints—*"Make it run on my machine too!"* and *"It's unplayable on a monochrome screen!"*—the author rewrote the entire application from scratch using **pure Xlib** (without any widget toolkits like Motif or XView) and implemented dedicated monochrome rendering algorithms.

1993年当時、筆者が所属していた大学の研究室にあった **Sun SPARCstation IPX**（SunOS 4.1.2 / X11R5）上で、最初は OpenWindows（OPEN LOOK）用アプリケーション **`olkiss`** として開発を始めました。

ところが、隣の研究室の友人が **SONY NEWS などの古いモノクロクライアント端末**を使っており、「自分の環境でも動くようにしろ」「モノクロ画面だと表示がおかしい」といった苦情を次々と寄せてきたため、それらに対応していくうちに、ツールキットを一切使わない **pure Xlib 実装**への全面書き換えや、ディザ法・誤差拡散法による本格的な**モノクロディスプレイ対応**を行うことになり、`xkiss` が誕生しました。

### 2. Design Philosophy: Pure Static Paper-Doll KISS
`xkiss` faithfully implements the classic static KISS specification (`PC98 kiss 2.24c` compatible)—focusing purely on dragging cells, switching sets and palettes, and pasting favorite compositions onto the X root window wallpaper.

Later, **yav** (who collaborated on `xkiss` and helped distribute it on NIFTY-Serve) went on to develop **`fkiss` (French-KISS!)**, which introduced event-driven scripting, animations, and external audio playback. Because the author preferred the simplicity and purity of the original static paper-doll concept over multimedia extensions, `xkiss` concluded its development at version `1.032` as a complete, lightweight implementation of classic KISS.

`xkiss` は、オリジナルの PC98版 `kiss 2.24c` が持っていた「純粋な静的配置の着せ替え遊び（セルの移動、セット・パレット切替、気に入った姿のルートウィンドウ貼り付け）」の再現に徹しています。

その後、`xkiss` の開発協力や NIFTY-Serve への転載を行っていた **yav** 氏によって、アニメーションや音声再生などのイベント拡張を備えた **`fkiss` (French-KISS!)** が開発されました。筆者は個人的にはアニメーションや音声へ拡張していく方向性を好まなかったため、`xkiss` としての開発は `1.032` をもって完結としました。

---

## Key Technical Features / 主な技術的特徴
* **Pure Xlib Implementation**: Zero external widget toolkit dependencies (`-lX11` only), ensuring high portability across 1990s UNIX workstations (SunOS, SONY NEWS, NEC EWS4800, FreeBSD, etc.).
* **Monochrome Display Support (`-m`, `-e`, `-r`)**: Includes built-in 4×4 ordered dithering (`-m`, inspired by `xloadmag`), error diffusion (`-e`, inspired by `xloadpic`), and reverse video (`-r`) for 1-bit displays.
* **Memory vs. Speed Trade-off (`-p`)**: Pre-renders all palette `Pixmap`s by default for instant palette switching, or dynamically repaints a single `Pixmap` per cell (`-p`) to conserve X server memory, with automatic deduplication of identical palettes.
* **Dirty-Rectangle Redrawing**: Minimizes X11 protocol overhead during cell dragging by clipping and updating only the union of the previous and current bounding boxes.
* **Root Window Wallpaper Paste (Mouse Button 2)**: Dragging with the middle mouse button copies the selected region directly onto the X root window background and preserves it after exit via `_XSET_ROOT_ID` and `RetainTemporary`.
* **Panic Mode (Mouse Button 3)**: Instantly iconifies the window (`XIconifyWindow`) with a single right-click.
* **"Love & Passion" Physics (`fix` value)**: Reproduces the original `PC98 kiss 2.24c` resistance and gradual loosening behavior for fixed (`fix`) clothing/accessory layers.

---

## Repository Contents / ファイル構成
The original 1993/12/15 distribution files are preserved verbatim (with a UTF-8 converted copy of the documentation added for browser readability):

* `xkiss.c` — Complete C source code (`xkiss 1.032`)
* `xkiss-doc.euc` — Original Japanese documentation and changelog (EUC-JP)
* `xkiss-doc.utf8.txt` — UTF-8 converted version of `xkiss-doc.euc` for modern browsers
* `makefile.xkiss` — Standalone Makefile
* `Imakefile` — Imakefile for `xmkmf`

---

## Build & Usage (Original 1993 Environment) / ビルドと使い方

```bash
# Using xmkmf
xmkmf
make

# Or using makefile.xkiss
make -f makefile.xkiss

# Run
./xkiss [options] [load_path] [config_file]
```

*(Note: Because `xkiss.c` was written in 1993 for SunOS 4.1.2 / X11R5 / GCC 2.4.5, modern compilers may require minor adjustments such as `int main` return types or `-Wno-implicit-int` flags.)*

* **Archive Handling (`.lzh`)**: `xkiss 1.032` only reads extracted files (`.cnf`, `.cel`, `.kcf`) from a directory and does not support passing `.lzh` archives directly as arguments. Later, a third-party derivative called **`xkiss++`** was created by another developer to add direct `.lzh` archive support.
* **LHA書庫（`.lzh`）の扱いについて**: `xkiss 1.032` は事前に展開済みのディレクトリおよび `.cnf` 等のファイルのみを直接読み込む仕様であり、`.lzh` ファイルを引数に指定して直接起動する機能には対応していません。本バージョンの公開後、他の開発者によって `.lzh` ファイルの直接読み込み等に対応させた派生版 **`xkiss++`** が作られました。

## Related Projects / 関連プロジェクト
* **[JINZO_KISS](https://github.com/UENO-Tomohiro/JINZO_KISS)** — A KISekae Set system (KISS) viewer for **Windows CE** (MIPS / SH3, `KISS GS2.24` compatible) created by the same author in the late 1990s.  
  同一作者によって1990年代後半に制作された、**Windows CE**（MIPS / SH3、`KISS GS2.24` 対応）向けの着せ替えセットシステム（KISS）ビューアです。


---

## Distribution / 配布条件
As stated in `xkiss-doc.euc`:
> 配布条件は、PC98版 kiss に従います。どんどん転載等行ってください。  
> *(Distribution follows the terms of the PC-98 version of KISS. Redistribution and archiving are freely permitted.)*
