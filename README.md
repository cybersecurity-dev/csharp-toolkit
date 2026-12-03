<div align="center">
    <p align="center">
        <a href="https://github.com/cybersecurity-dev/awesome-csharp-programming-language">
          <img width="8%" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/CSharp.svg" />
        </a>
    </p>

```mermaid
timeline
    title Evolution of C#

    1999 : Development begins
    2000 : C# publicly announced
    2002 : C# 1.0
         : Core object-oriented features
    2005 : C# 2.0
         : Generics
    2007 : C# 3.0
         : LINQ and lambda expressions
    2010 : C# 4.0
         : Dynamic binding
    2012 : C# 5.0
         : Async and await
    2015 : C# 6.0
         : String interpolation
    2017 : C# 7.0
         : Tuples and pattern matching
    2019 : C# 8.0
         : Nullable reference types
    2020 : C# 9.0
         : Records
    2021 : C# 10
         : Global using directives
    2022 : C# 11
         : Required members
    2023 : C# 12
         : Primary constructors
    2024 : C# 13
         : Params collections
    2025 : C# 14
         : Extension members
```

# [C#](https://dotnet.microsoft.com/en-us/languages/csharp) Development Toolkit
</div>

[![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://github.com/cybersecurity-dev/Bash-Toolkit?tab=readme-ov-file#programming-language)
[![Windows](https://custom-icon-badges.demolab.com/badge/Windows-0078D6?style=for-the-badge&logo=windows11&logoColor=white)](https://github.com/cybersecurity-dev/PowerShell-Toolkit?tab=readme-ov-file#programming-language)
[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)]()
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)]()

```mermaid
flowchart LR
    SOURCE["C# Source Code<br/>.cs files"]
    PROJECT["Project Configuration<br/>.csproj"]
    PACKAGES["NuGet Packages"]

    SOURCE --> BUILD["dotnet build"]
    PROJECT --> BUILD
    PACKAGES --> RESTORE["Package Restore"]
    RESTORE --> BUILD

    BUILD --> ROSLYN["Roslyn C# Compiler"]

    ROSLYN --> CHECK{"Compilation<br/>successful?"}

    CHECK -->|"No"| ERRORS["Syntax,<br/>type or<br/>reference errors"]
    ERRORS --> SOURCE

    CHECK -->|"Yes"| ASSEMBLY["Managed<br/>Assembly<br/>EXE or DLL"]

    ASSEMBLY --> IL["Common<br/>Intermediate<br/>Language"]
    ASSEMBLY --> META["Type<br/>Metadata"]
    ASSEMBLY --> MANIFEST["Assembly<br/>Manifest"]

    IL --> HOST[".NET Host"]
    META --> CLR["Common<br/>Language<br/>Runtime"]
    MANIFEST --> CLR
    HOST --> CLR

    CLR --> LOAD["Assembly Loading"]
    LOAD --> VERIFY["Type and<br/>Safety Checks"]
    VERIFY --> JIT["JIT<br/>Compilation"]
    JIT --> MACHINE["Native<br/>Machine Code"]
    MACHINE --> CPU["CPU<br/>Execution"]

    CLR --> GC["Garbage<br/>Collection"]
    CLR --> EXCEPT["Exception<br/>Handling"]
    CLR --> THREAD["Thread and<br/>Task Management"]

    GC -.-> MACHINE
    EXCEPT -.-> MACHINE
    THREAD -.-> MACHINE

    classDef source fill:#e3f2fd,color:#111,stroke:#1e88e5
    classDef compiler fill:#e8f5e9,color:#111,stroke:#43a047
    classDef decision fill:#fff3e0,color:#111,stroke:#fb8c00,stroke-width:2px
    classDef assembly fill:#f3e5f5,color:#111,stroke:#8e24aa
    classDef runtime fill:#e0f7fa,color:#111,stroke:#00838f
    classDef error fill:#ffebee,color:#111,stroke:#e53935

    class SOURCE,PROJECT,PACKAGES,RESTORE source
    class BUILD,ROSLYN compiler
    class CHECK decision
    class ASSEMBLY,IL,META,MANIFEST assembly
    class HOST,CLR,LOAD,VERIFY,JIT,MACHINE,CPU,GC,EXCEPT,THREAD runtime
    class ERRORS error
```

## 📖 Contents
- [Install Steps](#install-steps)
- [My Awesome Lists](#my-awesome-lists)
- [Contributing](#contributing)
- [Contributors](#contributors)

## Install Steps

<details>

<summary>For Debian, Ubuntu, Linux Mint</summary>

```bash
wget https://packages.microsoft.com/config/debian/12/packages-microsoft-prod.deb -O packages-microsoft-prod.deb && \
sudo dpkg -i packages-microsoft-prod.deb
```

```bash
rm packages-microsoft-prod.deb && \
sudo apt-get update && \
sudo apt-get install -y dotnet-sdk-9.0 
```

```bash
sudo dotnet workload update && \
dotnet --version
```

</details>


<details>
 
 <summary>For RHEL, Fedora, AlmaLinux</summary>
  
 ```bash
 sudo dnf update
 ```
 </details>

 <details>
 <summary>For Arch, Manjaro, EndeavourOS</summary>
  
 ```bash
sudo pacman -Syu
 ```
 </details>


### HelloWorld Project
```bash
dotnet new console -lang C# -o HelloWorld && \
cd ./HelloWorld && \
dotnet run
```

### HelloWorld GUI Project with [Avalonia UI: The Cross-Platform .NET UI Framework](https://avaloniaui.net/)
Install Avalonia
```bash
dotnet new install Avalonia.Templates
```
than

```bash
dotnet new avalonia.app -lang C# -o helloWorldGUI_wAvalonia && \
cd ./helloWorldGUI_wAvalonia && \
dotnet run
```


##

### My Awesome Lists
You can access the my awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing

[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors

[Thanks goes to these contributors](https://github.com/cybersecurity-dev/Csharp-Toolkit/graphs/contributors)!

[🔼 Back to top](#c-development-toolkit)
