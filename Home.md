Welcome to the Randomizer wiki! Here's all informations et documentation about the code.

# 💯 Methodology

To optimize your code et increase the quality of your work, see all the tools used for this project.

## GitFLow

This feature is necessary when you develop an application hors another type of code : it will allow you to add more control on the development et prevent some conflict or merge between branch.

Cheatsheet : [Git flow cheatsheet](https://danielkummer.github.io/git-flow-cheatsheet/) 

## SwiftLint

Today, XCode make a review dynamically to prevent error and warning in order to optimize your code. But to respect all conventions for the development, the tools SwiftLint will add some rules.
Source : [SwiftLint](https://github.com/realm/SwiftLint)

## SwiftLogger (NSLogger)

We can all agree that the console log of Xcode is well.. optimizable. To visualize and filter all the log, this application will help you in you work. Be careful about the nomenclature.

Source : [SwiftLogger](https://github.com/krugazor/SwiftLoggerServer#Server)
Source (but isn't maintained since 2019 so Xcode car prevent you to use it): [NSlogger](https://github.com/fpillet/NSLogger)

For this case, I will use a variant of this projet : [krugazor/SwiftLogger](https://github.com/krugazor/SwiftLoggerServer) which has different steps to install it.

Steps :
* Go in `xcodeproj` > `Swift Package` and add the link to the repertory https://github.com/krugazor/SwiftLoggerServer
* Check if SwiftLogger is present in `Build Phases` > `Dependancies` and `Link Binary With Librairies`
* Do an `Import Swiftlogger` in files when a want to print something

How to use it : 
* Import the framework on the file `import SwiftLoggerClient`
* Start the server with `SwiftLogger.setupForHTTP(URL(string: "http://logserver.local:8080")!, appName: "Test")`
* Use this nomenclature : 
   * `SwiftLogger.i(message: "This is an information")`
   * `SwiftLogger.d(message: "This is a debug message")`
   * `SwiftLogger.w(message: "This is a warning")`
   * `SwiftLogger.e(message: "This is an error")`
   * `SwiftLogger.i(data: somedata, fileExtension: "png")`
   * `SwiftLogger.d(data: somedata, fileExtension: "json")`
   * `SwiftLogger.w(data: somedata, fileExtension: "jpg")`
   * `SwiftLogger.e(data: somedata) // will use .bin as extension`

## Jazzy

The last one but not the least, the auto-generator of documentation Jazzy. This feature work with gem and will be your new god when you will have an heavy application. By respecting its syntax you will have a documentation actualized every time you want to have a look on all your features.

Source : [Jazzy](https://github.com/realm/jazzy)

To install the first time : `gem install jazzy` then `jazzy`

To activate : `jazzy`

How to use it : 
* `/// description` —> placé au-dessus ou à droite d’une structure/function/variable, elle permet de la documenter
* `/// - parameter:x` —> documenter le paramètre x
* `/// - returns` —> documenter la sortie d’une fonction

# 👍 Tips

* [Install a package](TIPS-Install-a-package)
* [Launch Screen with SwiftUI](https://betterprogramming.pub/launch-screen-with-swiftui-bd2958771f3b)
* [Install font](https://betterprogramming.pub/swiftui-basics-importing-custom-fonts-b6396d17424d)