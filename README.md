# retrofit

[![release](https://img.shields.io/github/v/release/MonotonicHQ/retrofit?display_name=release&label=release)](https://github.com/MonotonicHQ/retrofit/releases/latest)
[![wip](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2FMonotonicHQ%2Fhomebrew-tap%2Fmain%2FCasks%2Fretrofit%40wip.rb&search=version%20%22(.%2A)%22&replace=v%241&label=wip&color=orange)](https://github.com/MonotonicHQ/retrofit/releases?q=prerelease%3Atrue)
[![PostgreSQL 15 to 18](https://img.shields.io/badge/PostgreSQL-15%20to%2018-336791)](#install)
[![macOS, Linux](https://img.shields.io/badge/platform-macOS%2C%20Linux-lightgrey)](#install)
[![license: binary only](https://img.shields.io/badge/license-binary%20only-lightgrey)](LICENSE)
[![chat on Discord](https://img.shields.io/badge/chat-Discord-5865F2)](https://discord.gg/bNQudQDKjg)
[![docs](https://img.shields.io/badge/docs-docs.retrofit.sh-blue)](https://docs.retrofit.sh/current/)

**A command-line tool for PostgreSQL schema changes.**

Refactor, review, and merge your schema the way you do your code.

**[retrofit](https://retrofit.sh)** keeps a log of your schema changes, renders the forward and
reverse migrations from it, and warns you about data loss.

No retrofit command connects to a database. It emits SQL; you review it
and apply it.

[Install](#install) retrofit, then get started with the
[documentation](https://docs.retrofit.sh/current/):

- [Your first project](https://docs.retrofit.sh/current/your-first-project/): record changes and emit the SQL
- [Import existing SQL](https://docs.retrofit.sh/current/import-existing-sql/): start from a schema file or a dump
- [Use your migration runner](https://docs.retrofit.sh/current/use-retrofit-with-the-migration-runner-you-have/): keep the one you have
- [How retrofit works](https://docs.retrofit.sh/current/how-retrofit-works/): the model behind every command

The demos show retrofit beside
[Flyway](https://retrofit.sh/demos/flyway-adopt-retrofit/),
[Liquibase](https://retrofit.sh/demos/liquibase-adopt-retrofit/), and
[Rails](https://retrofit.sh/demos/rails-adopt-retrofit/).

See [what changed](https://docs.retrofit.sh/current/release-notes/), the
[latest release](https://github.com/MonotonicHQ/retrofit/releases/latest), and
[all builds](https://github.com/MonotonicHQ/retrofit/releases).

Report bugs and suggestions in
[Issues](https://github.com/MonotonicHQ/retrofit/issues/new/choose), and
ask questions on [Discord](https://discord.gg/bNQudQDKjg). Report security
vulnerabilities privately, as [SECURITY.md](SECURITY.md) describes.

> **Alpha.** The SQL that retrofit emits may be incorrect or damage data.
> Review it before you apply it, and keep backups. See the
> [known issues](https://docs.retrofit.sh/current/release-notes/#known-issues). Nothing is stable before
> 1.0.
>
> **Source.** The source is not public. The plan is to release it under
> an OSI-approved open-source license before 1.0.

## Install

With [Homebrew](https://brew.sh) on macOS or Linux:

```sh
brew install MonotonicHQ/tap/retrofit
```

Or with the install script:

```sh
curl -fsSL https://retrofit.sh/install | sh
```

The script installs the latest release to `~/.local/bin`, without sudo, and
checks the archive against the release's `checksums.txt` first. That
directory must be on your `PATH`; if it is not, the script prints the line to
add to your shell profile.

Check the installation:

```sh
retrofit --version
```

Releases are built for Linux with glibc 2.34 or later (Ubuntu 22.04, Debian
12, RHEL 9, and newer) and for macOS 13 Ventura or later, on amd64 and arm64.
Other platforms, Windows included, have no release build.

The SQL is for PostgreSQL 15 to 18, and 17 by default. The syntax read and
emitted is PostgreSQL 17's, so syntax new in 18 is not supported; see
[PostgreSQL versions](https://docs.retrofit.sh/current/postgresql-versions/).

[Install](https://docs.retrofit.sh/current/install/) in the docs covers release archives, shell
completions, and installing a specific version.

**WIP builds.** Each push to the `wip` branch is published as a WIP build once
CI passes, and a release is a WIP build that passed the full release checks.
To try one, run `brew uninstall retrofit`, then
`brew install MonotonicHQ/tap/retrofit@wip`, or pass `--wip` to the install
script:

```sh
curl -fsSL https://retrofit.sh/install | sh -s -- --wip
```

Before 1.0 neither promises compatibility between versions.

## Example

Record a table, [seal](https://docs.retrofit.sh/current/seals/) it, and rename a column:

```sh
retrofit init
retrofit schema create users
retrofit op add CreateTable people
retrofit op add AddColumn people id bigint identity=by_default
retrofit op add AddColumn people email text not_null=true
retrofit op add AddPrimaryKey people --column people.id name=people_pkey
retrofit op seal --reason "people can be stored"
retrofit op add RenameColumn people.email email_address
```

Each change is appended to the [oplog](https://docs.retrofit.sh/current/oplogs/), `users.oplog`. The op
for the rename names the column by its ID, so the rename breaks no
reference in the oplog. It comes with an advisory:

```
+ <rename-op>  RenameColumn      users.people.email
warning: apply-risk-rename-in-use: renaming column "users.people.email" breaks readers still using the old name
```

`retrofit snapshot` emits the schema at the head of the oplog. This is its
`CREATE TABLE` statement:

```sql
CREATE TABLE "users"."people" (
    "id" bigint GENERATED BY DEFAULT AS IDENTITY NOT NULL,
    "email_address" text NOT NULL,
    CONSTRAINT "people_pkey" PRIMARY KEY ("id")
);
```

## License

The binaries are published under the Retrofit Binary License
([LICENSE](LICENSE)), which grants no rights in the source. Every archive
holds the license and its third-party notices. The copyright holders are
listed in [AUTHORS](AUTHORS).
