This page describes the steps if you want to compile alphaTab on your machine to do some development. 

# Toolchain
The main development happens with the following toolchain that needs to be available on your system. Other compatible products (e.g for Linux/MacOS) might work but are not yet tested. 

- [Visual Studio 2017](https://visualstudio.microsoft.com/de/vs/) _used as main editor and compiler_
- [Xamarin](https://visualstudio.microsoft.com/de/xamarin/) _used as compiler for the Mobile App version_
- [Phase](https://github.com/CoderLine/Phase) _used as C# to Haxe compiler for the JavaScript version(contained in the alphaTab repository)_
- [Haxe 3.4.x](https://haxe.org/) _used as compiler for the JavaScript version_
- [Node.js](https://nodejs.org/en/) _used as HTTP test server and for some compilation steps_
- [uglify-js](https://www.npmjs.com/package/uglify-js) _used for minifying the compiled JavaScript output_

Install the above mentioned dependencies, open the AlphaTab.sln in the repository root and you should be able to compile without errors. For most bugfixes and development tasks the Xamarin version can also be ignored. 

# Toolchain background
AlphaTab uses a home-made compiler called [https://github.com/CoderLine/Phase](Phase) to compile the C# code base into Haxe. From there it is then compiled to JavaScript. Haxe was already used in the past by alphaTab and has shown very good performance in the resulting JavaScript. 

Unfortunately the Haxe IDEs were always lacking of some essential development tools. After many years of using Haxe the code base became not properly maintainable in this language and we moved to C# with mature language features and amazing tools. Long time alphaTab was using some C# to JavaScript compilers ([Salterelle](https://github.com/Saltarelle/SaltarelleCompiler), [SharpKit](https://github.com/SharpKit/SharpKit)). With the release of Roslyn and the fast evolving of the C# language those compilers could not catch up with the new language features. Also the compilers were suffering of quite some restrictions regarding the base class library. Various bugs in alphaTab were caused by this issues. 

This was the birth of Phase. Phase uses [Roslyn](https://github.com/dotnet/roslyn), the .net compiler developed by Microsoft as core. Phase uses the SemanticModel and SyntaxTree provided by a Roslyn compilation to traverse all types and translates them to Haxe. It also provides a basic 




Overall the core codebase aims to use as less framework specific components as possible as it will likely not be available on the target platform. 

