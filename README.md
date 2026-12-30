# Tavrn-Network-Coordinator

Tavrn is a self-hosted, decentralized, open-source chat platform. A Network Coordinator connects
[Tavrn Nodes](https://github.com/ArvurRobin/Tavrn-Node) into a Network, so that their users can write to and call
each other. It also has a directory of the Tavrn Servers on these Nodes that want to be found. It is optional, stores
no user accounts and cannot read messages.

**Status:** just started. The program builds and starts, but has no features yet.

## Build

You need:

- [Git](https://git-scm.com)
- The [.NET 11 SDK](https://dotnet.microsoft.com/download/dotnet/11.0)
- For the native build, a C compiler: on Ubuntu and Debian the packages `clang` and `zlib1g-dev`, on Windows the
  workload "Desktop development with C++" of Visual Studio

Get the code together with [Tavrn-Core](https://github.com/ArvurRobin/Tavrn-Core), which lies in the folder `core`:

```shell
git clone --recurse-submodules https://github.com/ArvurRobin/Tavrn-Network-Coordinator.git
cd Tavrn-Network-Coordinator
```

Start the program while developing:

```shell
dotnet run --project src/Tavrn.Coordinator
```

Build the native program into the folder `publish`:

```shell
dotnet publish src/Tavrn.Coordinator --output publish
```

If the folder `core` is empty, run `git submodule update --init`.

## Rules for the code

The build stops when code breaks a rule on formatting, naming or forbidden calls. This command repairs the formatting:

```shell
dotnet format
```

The rules come from Tavrn-Core. `.editorconfig` is a copy of `core/.editorconfig` and must stay the same.

## Licence

Tavrn is free software under the [AGPL-3.0](LICENSE). Whoever offers a modified version to others, also as a hosted
service, must publish their changes.

An [extra permission for the App Store](LICENSE-EXCEPTION.md) is planned. It is still a draft, and contributions from
others can only be accepted once it is final.

## Security

Please report security holes [privately](SECURITY.md).
