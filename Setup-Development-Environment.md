This page describes the steps if you want to compile alphaTab on your machine to do some development. 

# Toolchain
The main development happens with the following toolchain that needs to be available on your system. Other compatible products (e.g for Linux/MacOS) might work but are not yet tested. 

- [Visual Studio 2017](https://visualstudio.microsoft.com/de/vs/) _used as main editor and compiler_
- [.net 4.7.2](https://dotnet.microsoft.com/download/thank-you/net472-developer-pack) _used as desktop compilation target_
- [Xamarin](https://visualstudio.microsoft.com/de/xamarin/) _used as compiler for the Mobile App version_
- [Phase](https://github.com/CoderLine/Phase) _used as C# to Haxe compiler for the JavaScript version(contained in the alphaTab repository)_
- [Haxe 3.4.x](https://haxe.org/) _used as compiler for the JavaScript version_
- [Node.js](https://nodejs.org/en/) _used as HTTP test server and for some compilation steps_
- [uglify-js](https://www.npmjs.com/package/uglify-js) _used for minifying the compiled JavaScript output_

Install the above mentioned dependencies, open the AlphaTab.sln in the repository root and you should be able to compile without errors. For most bugfixes and development tasks the Xamarin version can also be ignored. 

Be sure that you start your work off the `develop` branch. Best is to start a new branch for any feature/bugfix you plan to make (see [Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)) 

# Toolchain background
AlphaTab uses a home-made compiler called [https://github.com/CoderLine/Phase](Phase) to compile the C# code base into Haxe. From there it is then compiled to JavaScript. Haxe was already used in the past by alphaTab and has shown very good performance in the resulting JavaScript. 

Unfortunately the Haxe IDEs were always lacking of some essential development tools. After many years of using Haxe the code base became not properly maintainable in this language and we moved to C# with mature language features and amazing tools. Long time alphaTab was using some C# to JavaScript compilers ([Salterelle](https://github.com/Saltarelle/SaltarelleCompiler), [SharpKit](https://github.com/SharpKit/SharpKit)). With the release of Roslyn and the fast evolving of the C# language those compilers could not catch up with the new language features. Also the compilers were suffering of quite some restrictions regarding the base class library. Various bugs in alphaTab were caused by this issues. 

This was the birth of Phase. Phase uses [Roslyn](https://github.com/dotnet/roslyn), the .net compiler developed by Microsoft as core. Phase uses the SemanticModel and SyntaxTree provided by a Roslyn compilation to traverse all types and translates them to Haxe. It also provides a basic base class library and type system to interact with Haxe and supports some compiler specific extensions to write any code needed for the alphaTab codebase. Be aware that not all C# language features are fully supported and the BCL covers only the bare minimum. 

# Project Structure

* `Build` - This is the build output folder 
* `Documentation` - This is the source for the documentation hosted at docs.alphatab.net
* `Font` - This is the folder for the Font used for rendering the music notation symbols
* `Phase` - Here lives the Phase compiler as binary. 
* `Samples` - Here are the sample projects for .net 
* `Source\AlphaTab\lphaTab.Shared.shproj` - This is the shared cross-platform code base 
* `Source\AlphaTab.JavaScript\AlphaTab.JavaScript.csproj` - This is the JavaScript version of alphaTab utilizing the Phase compiler
* `Source\AlphaTab.CSharp\AlphaTab.CSharp.csproj` - This is the .net version of alphaTab covering netstandard2.0, net471 and MonoAndroid60 target frameworks
* `Source\AlphaTab.Test\AlphaTab.Test.shproj` - This is the shared cross-platform code base for the unit tests
* `Source\AlphaTab.Test.CSharp\AlphaTab.Test.CSharp.csproj` - This is the .net version of the unit tests
* `Source\AlphaTab.Test.Js\AlphaTab.Test.Js.csproj` - This is the JavaScript version of the unit tests using Jasmine as test runner  
* `Tools` - Some project specific tools live here
