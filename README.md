# sysdata

**See what is inside macOS "System Data", and other space you can't see in Finder.**

The grey *System Data* bar in System Settings > General > Storage can take 50 GB or more, and macOS doesn't tell you what's in it. `sysdata` measures the usual suspects and tells you how to clean each one.

- **Read-only.** It never deletes, moves or changes anything.
- **One file, no dependencies.** Plain bash, works with the bash that ships with macOS.
- **Fast.** It only looks in known places, so it doesn't scan your whole disk.

```
      SIZE  WHAT                         HOW TO CLEAN
   31.2 GB  Docker disk image            docker system df, then docker system prune (read what it removes first).
            ~/Library/Containers/com.docker.docker/Data/vms/0/data/Docker.raw
   27.5 GB  iPhone/iPad backups          Finder > your device > Manage Backups.
            ~/Library/Application Support/MobileSync/Backup
   12.4 GB  Xcode DerivedData            Safe to delete with Xcode closed; rebuilt on next build.
            ~/Library/Developer/Xcode/DerivedData
    6.1 GB  Other app caches             Mostly safe with apps closed; they are rebuilt. Don't delete the folder itself.
            ~/Library/Caches
    ...
Total shown: 84.6 GB

Time Machine local snapshots: 3
  macOS counts them as System Data and deletes them when it needs space.
```

*(Example output.)*

## Install

Read the script first: it's one short file. Then:

```bash
curl -fsSL https://raw.githubusercontent.com/portillohn/sysdata/main/sysdata -o sysdata
chmod +x sysdata
./sysdata
```

Options: `--all` (also show items under 100 MB), `--no-color`, `--help`, `--version`.

## What it checks

| Area | Items |
|---|---|
| Everyday | Caches, logs, iPhone/iPad backups, old iOS update files, Mail attachments you opened, Messages attachments, Trash, leftover macOS installers, Time Machine local snapshots (count) |
| Apple development | Xcode DerivedData, device support files, archives, simulators and their caches, CocoaPods, Swift Package Manager |
| Other development | Docker disk image, Android emulators and SDK, Gradle, npm, pnpm, Yarn, Homebrew, pip, uv, Conda, Flutter/Dart |

## Protected folders

macOS protects some folders, like iPhone backups, Mail, Messages and the Trash. `sysdata` tells you which ones it couldn't fully measure. To include them, give your terminal app (Terminal, iTerm…) **Full Disk Access** in *System Settings > Privacy & Security > Full Disk Access*, then run it again.

## Good to know

- Sizes are what's actually used on disk, so sparse files like `Docker.raw` show their real size.
- `sysdata` can't see the size of Time Machine local snapshots: macOS doesn't report it. It counts them.
- Before deleting anything, make sure you have a backup.

## Español

**Descubre qué hay dentro de «Datos del sistema» en macOS.** `sysdata` solo lee tamaños: nunca borra ni cambia nada. Mide los sitios habituales (cachés, copias del iPhone, Xcode, Docker, emuladores de Android, npm, Homebrew…) y te dice cómo limpiar cada uno. Para medir las carpetas protegidas, da **Acceso total al disco** a tu app de Terminal en *Ajustes del Sistema > Privacidad y seguridad*.

## About

Made by Kevin, the developer of [Revivo](https://revivomac.com), a Mac cleaner. `sysdata` is free and independent of it: use whichever you like, or neither. Step-by-step guides for each item are at [revivomac.com/guides](https://revivomac.com/guides/).

Issues and pull requests are welcome.

## License

MIT
