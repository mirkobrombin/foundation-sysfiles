# sysfiles

The small files a system service reads and writes, for Foundation programs.

- `Settings` holds the `NAME=value` lines of files such as `os-release`, `locale.conf` or
  `machine-info`. `ReadSettings` and `ParseSettings` read them, `Unquoted` and `ShellQuoted` take
  quotes off a value and put them on.
- `WriteAtomic` replaces a file so that a reader sees the old content or the new, never half of
  it. `Remove` deletes one and does not mind when it is already gone.
- `UserID` and `GroupID` find a user or a group by name.
- `Trimmed` reads a file the kernel serves and `Put` sets one in a single write. `ProgramName`
  gives the name the program was started with, as Go's `os.Args[0]`.
- `FirstLine`, `Exists`, `Parent`, `Base`, `MakeDirectories`, `Children`, `ChildrenWith` and
  `Directories` cover the rest.

## Use

```
dependency sysfiles ^0.1.0 registry foundation
```

```foundation
import sysfiles

fn prettyName() String {
    sysfiles.ReadSettings("/etc/os-release").Get("PRETTY_NAME")
}
```

## License

MIT OR Apache-2.0.
