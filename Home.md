Welcome to the Randomizer wiki! Here's all informations et documentation about the code.

# Methodology

To optimize your code et increase the quality of your work, see all the tools used for this project.

## SwiftLint

Today, XCode make a review dynamically to prevent error and warning in order to optimize your code. But to respect all conventions for the development, the tools SwiftLint will add some rules.
Source : [SwiftLint](https://github.com/realm/SwiftLint)

## NSLogger

We can all agree that the console log of Xcode is well.. optimizable. To visualize and filter all the log, this application will help you in you work. Be careful about the nomenclature.

Source : [NSlogger](https://github.com/fpillet/NSLogger)

For this case, I will use a variant of this projet : [krugazor/NSlogger](https://github.com/krugazor/NSLogger) which has different steps to install it.

Steps :
* Go in `xcodeproj` > `Swift Package` and add the link to the repertory https://github.com/krugazor/NSLogger
* Check if NSLogger is present in `Build Phases` > `Dependancies` and `Link Binary With Librairies`
* Do an `Import NSLogger` in files when a want to print something
* Replace all `print()`by `Logger.shared.log(.app, .debug, "Message")`
* Download the application on the first source on GiHub
* Start the application
* Run the project


## Jazzy

The last one but not the least, the auto-generator of documentation Jazzy. This feature work with gem and will be your new god when you will have an heavy application. By respecting its syntax you will have a documentation actualized every time you want to have a look on all your features.

Source : [Jazzy](https://github.com/realm/jazzy)

To install the first time : `gem install jazzy` then `jazzy`

To activate : `jazzy`

How to use it : 
* `/// description` —> placé au-dessus ou à droite d’une structure/function/variable, elle permet de la documenter
* `/// - parameter:x` —> documenter le paramètre x
* `/// - returns` —> documenter la sortie d’une fonction

# Tips

* [Install a package](TIPS-Install-a-package)
* [Launch Screen with SwiftUI](https://betterprogramming.pub/launch-screen-with-swiftui-bd2958771f3b)
* [Install font](https://danielbernal.co/stretched-launch-screen-images-in-swiftui-the-fix/)