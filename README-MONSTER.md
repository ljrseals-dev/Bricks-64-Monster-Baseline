# BRICK-OS monster package (v0.2.0 + third-party)

Combines:

1. **brick-os-v0.2.0-complete/** (included as the original zip for cleanliness) — full BRICK-OS / Silica LLM-OS tree.

2. **third-party/Exhume/**  
   - LICENSE (MIT) + README.md  
   - skills/ — 16 Claude Code SKILL.md files for byte-matching decompilation  
   - Exhume-source-master.zip — complete upstream source  

3. **third-party/zstd/**  
   - LICENSE (BSD) + COPYING (GPLv2)  
   - README.md, Makefile, CMakeLists.txt  
   - zstd-source-dev.zip — abedegno/zstd (fork of meta/zstd) source  

## License notes

- Exhume: MIT. Keep copyright notice. Master prompt prefers git submodule over full vendor.
- zstd: dual BSD / GPLv2. Source only; build binaries yourself.
- BRICK-OS: follow licenses inside the tree and the master prompt (especially Borland recovered-sources warning).

## Keeping the OS clean

Prefer git submodules for Exhume and zstd in a public repo. This zip is a one-shot delivery so you can create the clean repo.

No pre-built binaries are included. No recovered Borland sources are included.

## Build notes (not executed here)

zstd:
```
cd third-party/zstd
unzip zstd-source-dev.zip
cd zstd-dev
make -j$(nproc)
```

Exhume: see its README (Node + Python + original disk images you supply).
