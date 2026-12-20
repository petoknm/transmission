# Transmission — Low-Memory / High-Torrent-Count Fork

A focused fork of [Transmission](https://github.com/transmission/transmission) (based on **v4.1.5**) optimized for **memory-constrained NAS devices** running **thousands of torrents and millions of file entries** (e.g. Anna's Archive / bulk archiving workloads on a 1 GB RAM ARMv7 NAS).

> Looking for the original Transmission README? See [README.upstream.md](./README.upstream.md).

---

## Why This Fork Exists

Upstream Transmission assumes a typical desktop/seedbox workload (tens to a few hundred torrents) and keeps every torrent's full file list, file-to-piece map, and 20-byte SHA-1 piece hash array permanently resident in RAM — even for stopped, queued, or 0-peer torrents. It also serializes every file's full relative path, wanted flag, priority, and mtime into `.resume` files on every save.

On a bulk archiving workload (**1,805 torrents / 3.56 million file entries**) on a **1 GB RAM ARMv7 Alpine Linux NAS**, stock `transmission-daemon 4.1.2` consumed **1.45 GB** of anonymous memory, wrote **452 MB** of `.resume` files, and took **5–7 minutes** to start.

This fork eliminates that overhead **without reducing peer limits, cache size, or breaking `.resume` / JSON-RPC compatibility**.

---

## Measured Results

Benchmarked on a **Zyxel NAS542** (dual-core 1.2 GHz ARMv7, 1 GB RAM, Alpine Linux v3.24, 4× HDD RAID10) with **1,805 torrents** containing **3,557,748 file entries** (`303 MB` of `.torrent` files on disk):

| Metric | Stock `4.1.2` | This Fork (`nas-memory-opt`) | Improvement |
| :--- | :---: | :---: | :---: |
| **`transmission-daemon` Total Memory (`RSS + Swap`)** | 1,451 MB | **218 MB** | **−85.0%** |
| **`VmData`** | 1,453 MB | **214 MB** | **−85.3%** |
| **`VmPeak`** | 1,517 MB | **376 MB** | **−75.2%** |
| **`.resume` Directory Size on Disk** | 452.1 MB | **20.7 MB** | **−95.4%** |
| **Shutdown Time (saving all 1,805 torrents)** | ~50–60 s | **16 s** | **−70%+** |
| **Startup Time (all 1,805 loaded & RPC up)** | ~300–420 s | **139 s** | **~2.5–3× faster** |

---

## What Changed

All changes live in `libtransmission` on branch `nas-memory-opt`:

### 1. On-Demand Piece SHA-1 Hashes (`pieces_`)
* Piece SHA-1 hashes (20 bytes/piece, incompressible random bytes) are **only** needed during piece verification and active downloading.
* `tr_torrent_metainfo::unload_pieces()` releases the `pieces_` vector back to the OS for **Stopped**, **Queued** (`DownloadWait` / `SeedWait`), **Seeding** (100% complete), and **0-peer idle Downloading** torrents (≥ 60s idle).
* When a piece needs verification (`tr_ioTestPiece()`, `piece_hash()`, or `verify_torrent()`), a streaming `PiecesOnlyHandler` reloads only `info.pieces` directly from the `.torrent` file on disk under the session lock without parsing file lists.

### 2. Lazy File-List & `tr_file_piece_map` Unloading
* Unloads `tr_torrent_files::files_` and `tr_file_piece_map` (`file_bytes_`, `file_pieces_`, `edge_pieces_`) for **Stopped**, **Queued**, and **0-peer idle Seeding / Downloading** torrents (≥ 60s idle), while keeping lightweight summary fields (`file_count`, `total_size`, `name`, `info_hash`, `labels`, `download_dir`, `percentDone`, tracker list) resident.
* Reloads transparently via a streaming `FilesOnlyHandler` (with identical duplicate-path validation to `MetainfoHandler`) on disk I/O, verification, file move/delete/rename, or RPC `torrent-get` requests that ask for per-file fields (`files`, `fileStats`, `wanted`, `priorities`, `primary-mime-type`).
* Torrents with custom renamed paths (`has_custom_file_paths_`) stay resident so renames are never lost on reload.
* If a `.torrent` file is missing or unreadable on reload, getters return safe empty/zero fallbacks and record a `TR_STAT_LOCAL_ERROR` instead of crashing.

### 3. Compact `.resume` Serialization & Faster Startup
* Omits `TR_KEY_files` when no files were renamed (`!has_custom_file_paths()`), `TR_KEY_dnd` when all files are wanted, `TR_KEY_priority` when all files are normal priority, and `TR_KEY_mtimes` when all mtimes are zero.
* Prevents `.resume` saves from force-reloading unloaded file lists from disk.
* Skips per-file `stat()` calls in `ResumeHelper::load_checked_pieces()` when `checked_pieces` is empty (`has_none()`), eliminating millions of redundant `stat()` syscalls on startup.

---

## Compatibility & Tradeoffs

* **100% `.resume` & JSON-RPC compatible:** Stock Transmission 4.x already treats omitted `files`, `dnd`, `priority`, and `mtimes` keys in `.resume` files as defaults. You can switch between stock Transmission and this fork cleanly.
* **Data integrity unchanged:** Every downloaded piece is still SHA-1 verified (`tr_ioTestPiece()` rejects pieces if piece-hash reload fails). Background verification refuses to unload `files_` or `pieces_` while active.
* **Known tradeoffs:**
  * **Edge-piece priority boost:** When all files in a torrent have `TR_PRI_NORMAL`, `piece_priority()` returns `TR_PRI_NORMAL` directly instead of reloading `fpm_` to boost the first/last piece of each file (media preview optimization).
  * **RPC file-list queries:** Calling `torrent-get` with per-file fields (`files`, `fileStats`, etc.) for all torrents at once will temporarily reload their file lists until the next idle-unload pass. Lightweight fields (`name`, `hashString`, `labels`, `totalSize`, `percentDone`, `fileCount`) never trigger a reload.

---

## Building & Testing

### Host Build + Unit Tests
```bash
cmake -S . -B build-host -G Ninja \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DENABLE_DAEMON=ON -DENABLE_CLI=ON -DENABLE_TESTS=ON \
  -DENABLE_GTK=OFF -DENABLE_QT=OFF -DENABLE_MAC=OFF \
  -DRUN_CLANG_TIDY=OFF

cmake --build build-host -j$(nproc)
ctest --test-dir build-host --output-on-failure -j$(nproc)
```

Includes 6 new unit tests in `tests/libtransmission/torrent-metainfo-test.cc` covering piece-hash unload/reload, file-list unload/reload, verification after unload, renamed-file protection, duplicate-path rejection on reload, and missing `.torrent` safe fallbacks (**540/540 `ctest` tests passing**).

### License
Same as upstream Transmission: GNU GPL v2 / v3 (see [COPYING](./COPYING) and [README.upstream.md](./README.upstream.md)).
