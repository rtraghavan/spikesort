# AGENTS.md — Spikesort

Guidance for coding agents and contributors working in this repository.

## Project purpose

**Spikesort** is a MATLAB GUI (with command-line modes) for sorting spike waveforms in **NEV** files — the native format used by Blackrock and Ripple recording systems. It can load NEV files, display and cluster waveforms, apply automatic sorters (mixture-of-Gaussians and NASNet), and **write sort codes back into the NEV file**.

Maintained by the Smith Laboratory. Upstream origin historically: [SmithLabNeuro/spikesort](https://github.com/SmithLabNeuro/spikesort). Cite usage as described in `README.md`.

**Critical safety rule:** Spikesort modifies NEV files in place. Always work on copies/backups of real data. Never treat write paths as dry-run by default.

## Languages and stack

| Area | Tech |
|------|------|
| Application / GUI | MATLAB (`.m`), heavy use of MATLAB Handle Graphics and `global` state |
| Display acceleration | C MEX (`genSpikeMapColor.c`) + prebuilt `.mex*` binaries |
| Auto-sort (MoG) | MATLAB under `mogsort/` |
| Auto-sort (NASNet) | MATLAB inference in submodule `nasnet/`; network **training** is Python/TensorFlow in `nasnet/training/` |
| Nested utilities | `nasnet/nevutils/` (NEV/NSX helpers, includes its own MEX) |

There is **no** Node/Python package manager, Makefile, or CI workflow at the repo root. “Build” means MATLAB path setup and optional MEX recompilation. There is **no** automated test suite in this repo.

## Repository layout

```
.
├── spikesort.m              # Main entry: GUI + CLI modes
├── spikesort_gui.m          # GUI callbacks / sort operations (largest file)
├── spikesort_nevscan.m      # NEV header/scan when files are loaded
├── spikesort_write2.m       # Writes unit/sort codes into NEV packets
├── readWaveforms2*.m        # Waveform I/O (sync, timer, sparse)
├── loadSort.m / saveSort.m  # Persist in-progress sorts
├── manageTempFiles.m        # Temp/cache lifecycle
├── cleanSpikesortCache.m    # Inspect/clean cache directory
├── genSpikeMapColor.c       # MEX source for waveform image map
├── genSpikeMapColor.mex*    # Platform binaries (committed)
├── genSpikeMapColorMatlab.m # Slow MATLAB fallback (marked NOT USED in README)
├── getSNR.m / justSNR.m     # SNR utilities (Kelly et al. 2007)
├── chanPlot.m, plx2nev.m, plxSortFromNEV.m, waves2nev.m  # Utilities
├── mogsort/                 # Mixture-of-Gaussians sorter
│   ├── mogSorter.m / mogSorter2.m
│   ├── mogSortOptions.m
│   └── NasOnMog.m           # Combine NASNet + MoG labels
├── nasnet/                  # Git submodule → SmithLabNeuro/nasnet
│   ├── nasnet.m             # MATLAB classifier entry
│   ├── networks/, UberNet_* # Trained weights/biases
│   ├── training/NASNet.py   # Python training (separate env)
│   └── nevutils/            # Nested submodule (NEV utils)
├── README.md / README.pdf   # User-facing docs / GUI tutorial
└── spikesort command line example.txt
```

Supporting binaries/docs at the root (`*.docx`, `README.pdf`, committed MEX files) are part of the distributed tool; do not delete them casually.

## Clone and path setup

This repo uses **nested git submodules**. Always clone recursively:

```bash
git clone <this-repo-url> --recursive
# or, if already cloned:
git submodule update --init --recursive
```

Without `nasnet` (and its nested `nevutils`), NASNet sorting and some NEV helpers will be missing.

In MATLAB, either:

1. `cd` to the repo root and run `spikesort` (it `addpath(genpath(...))` on the folder containing `spikesort.m`), or  
2. Add the repo root to the MATLAB path yourself before calling entry points.

`spikesort` also reorders **FieldTrip** folders to the bottom of the MATLAB path when present, to avoid name clashes. Be careful adding toolboxes that shadow Spikesort or MEX function names.

## How to run

### GUI

```matlab
spikesort                              % file dialog
spikesort({'/path/a.nev','/path/b.nev'})
```

`spikesort.m` registers trailing options with `inputParser.addOptional` (positional slots after `filenames`), **not** `addParameter` name-value pairs. Pass values in this order; omit trailing defaults as desired. Do not pass option name strings — they are treated as positional values and usually fail validation.

| # | Slot | Default | Role |
|---|------|---------|------|
| 1 | `doSparse` | `false` | Sparse waveform load. Numeric value = per-channel spike cap (e.g. `10000`). `true` uses the default cap of ~50,000. |
| 2 | `noSort` | `false` | Keep input file order (affects raster panel) |
| 3 | `readOnly` | `false` | Load/inspect without interactive write workflow |
| 4 | `readOnlyChannel` | `true` | Channel selection for read-only modes (logical or row vector) |
| 5 | `writeOnly` | `false` | Write mode using a matching `tempsort_*` for the NEV set. Requires **exactly one** matching temporary sort; if multiple match, write cancels (`writeOnlyValid` stays false). |
| 6 | `readOnlyWithNasnet` | `false` | Intended: batch NASNet sort — **currently broken** (see below) |
| 7 | `readOnlyWithMoG` | `false` | Intended: batch MoG (+ NASNet) sort — **currently broken** (see below) |
| 8 | `gamma` | `0.2` | NASNet threshold (for batch modes) |
| 9 | `net` | `'UberNet_N50_L1_'` | Network name prefix (for batch modes) |
| 10 | `sortCode` | `[255 0]` | Sort-code mapping for NASNet (for batch modes) |

`doTimer` is **unsupported / omit**: its `addOptional` registration is commented out; there is no slot for it (timer loading is hard-disabled internally).

**Known caveat — batch NASNet/MoG CLI modes:** The outer `spikesort` parser can accept positional flags for slots 6–10, but the nested local function `ReadOnlyData` (in `spikesort.m`, not a separate submodule file) also uses `addOptional` while its call sites pass **name-value** strings (`'readOnlyWithNasnet', …`, `'readOnlyWithMoG', …`). Those strings fail logical validation before sorting. Do **not** treat batch CLI modes as working until those internal calls (or `ReadOnlyData`'s parser) are fixed. Plain `readOnly` (slot 3) only calls `ReadOnlyData(filenames, readOnlyChannel)` and is unaffected. GUI MoG/NASNet actions in `spikesort_gui.m` are separate paths.

`spikesort command line example.txt` shows name-value style calls that do **not** match the outer parser either — prefer the positional examples below for modes that actually work.

```matlab
% GUI open: doSparse=10000, noSort=true (slots 1–2)
spikesort({'path/file_0002.nev','path/file_0001.nev'}, 10000, true);

% Plain readOnly for channels 1:10 (slots 1–4) — works
filepath = 'path/file.nev';
spikesort(filepath, false, false, true, 1:10);

% readOnlyWithNasnet / readOnlyWithMoG: outer positional form would look like
% the slot table above, but the internal ReadOnlyData call currently fails —
% do not use these batch modes until fixed in spikesort.m.
```

Intended batch precedence in the CLI example file (aspirational while broken): **MoG → NASNet → readOnly**.

### Utilities

- Convert / export: `plx2nev`, `plxSortFromNEV`, `waves2nev`
- SNR: `justSNR`, `getSNR`
- Cache hygiene: `cleanSpikesortCache`, `manageTempFiles` — **dangerous if the cache dir is wrong.** First-run default can be the current working directory (often the repo root). Before cleaning, inspect `getpref('spikesort','cacheDirectory')` and prefer a dedicated empty/cache-only directory: confirmed cleanup deletes **every non-directory file** in that path (not only `tempsort*` / `savedSort*`).

### MEX rebuild

Prebuilt `genSpikeMapColor.mex*` files ship for several platforms. To rebuild on the current machine:

```matlab
cd <spikesort-repo-root>
mex genSpikeMapColor.c
```

Prefer fixing/rebuilding the MEX over relying on `genSpikeMapColorMatlab.m` (much slower; README marks it unused).

## Cache, prefs, and temp files

On first run, Spikesort creates MATLAB prefs under `spikesort` (version, `cacheDirectory`). Cache layout typically includes:

- `spikesortunits/ch*.mat` — cached waveforms per channel  
- `spikesortunits/hist*.mat` — sort history  
- `tempsort_*.mat` — in-progress sort snapshot on exit  
- `savedSort*` — saved sorts  

Disk speed for the NEV file **and** the cache directory dominates performance. Do not hard-code machine-specific cache paths in shared code; use prefs / GUI “set cache”.

## Architecture notes for agents

1. **Entry vs GUI split:** `spikesort.m` owns startup, prefs, file load, CLI modes, and GUI construction. `spikesort_gui.m` owns interactive operations (select/move spikes, PCA, thresholds, MoG/NASNet callbacks, redraw).
2. **Globals:** Shared state uses MATLAB `global`s (`FileInfo`, `Handles`, `WaveformInfo`, `ssDat`, `guiVals`, etc.). Changes to one file often require checking the other for matching field names and lifecycle.
3. **NEV writes:** `spikesort_write2.m` patches unit bytes in existing packets. Treat binary layout (`PacketSize`, `BytesPerSample`, header offsets) as fragile — validate with copies of small NEVs.
4. **Submodules are separate repos:** Prefer fixing NASNet/nevutils upstream (or in those submodule checkouts) rather than vendoring copies into the spikesort root. Bump submodule SHAs deliberately and document why.
5. **MoG lives in-tree:** `mogsort/` is part of this repo; API surface is `mogSorter` / `mogSorter2` / `mogSortOptions`.
6. **NASNet training ≠ inference:** Python training under `nasnet/training/` does not run inside the MATLAB GUI path. Do not assume TensorFlow is available in a MATLAB-only environment.

## Conventions

- Match existing MATLAB style: function files named after the primary function, file headers with brief `%` usage comments.
- Prefer extending `inputParser` options in `spikesort.m` over ad-hoc `varargin` parsing elsewhere. New options today must follow the existing `addOptional` positional order (or migrate the parser to `addParameter` in a dedicated change).
- Keep platform MEX binaries in sync when changing `genSpikeMapColor.c` (or document that users must recompile).
- Ignore MATLAB autosaves (`*.asv`) — already in `.gitignore`.
- User docs: update `README.md` for file-list / usage changes; deep GUI tutorial lives in `README.pdf` (binary — edit only if you can regenerate it).

## Where not to edit carelessly

| Path / artifact | Why |
|-----------------|-----|
| `spikesort_write2.m` and NEV binary I/O | Data-corrupting if wrong |
| Committed `*.mex*` / weight files (`UberNet_*`) | Platform/binary assets; regenerate rather than hand-edit |
| `nasnet/` and `nasnet/nevutils/` without submodule workflow | Easy to break nested checkout or accidentally commit submodule dirt into the wrong repo |
| Global field contracts between `spikesort.m` and `spikesort_gui.m` | Silent GUI breakage |
| Cache/temp cleanup logic | Can delete in-progress sorts |
| Issue templates under `.github/ISSUE_TEMPLATE/` | Unrelated to app logic; leave unless asked |

## Docs map

| Doc | Use |
|-----|-----|
| `README.md` | Authors, citation, clone, file list, MEX/NEV/performance notes |
| `README.pdf` | GUI tutorial |
| `spikesort command line example.txt` | Compact CLI examples |
| `nasnet/README.md` | NASNet train/classify instructions |
| `nasnet/nevutils/README.md` | NEV/NSX utility overview |
| This `AGENTS.md` | Agent-oriented layout, run/build, gotchas |

There is no `CONTRIBUTING.md`, `CLAUDE.md`, or automated test harness. For behavioral checks, use small disposable NEV copies in MATLAB (GUI smoke + `readOnly*` / `writeOnly` paths as appropriate).

## Suggested verification checklist

When changing sorter or I/O code:

1. `git submodule status --recursive` shows `nasnet` and nested `nevutils` checked out. A leading `-` means uninitialized/empty.  
2. In MATLAB from repo root, put the tree on the path first, then check entry points:
   ```matlab
   addpath(genpath(pwd));  % or the absolute repo root
   which spikesort
   which nasnet
   which mogSorter
   ```
3. Open GUI on a **backup** NEV; load one channel; confirm waveform display (MEX path).  
4. If touching write path: confirm sort codes change only on intended packets, then restore from backup.  
5. If touching MEX C: recompile and smoke-test waveform image rendering on this OS/arch.
