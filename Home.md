This is a description of the structure of BookCollector

Screens
* Start
* Main
* Import
* Tools (Flyout window on the shell)
* Settings (???)

Start sequence
* Application - OnStartup
* Configure services (Automapper, dependency injection, logging)
* Initialize application controller
* Show shell
    * When loaded send -> ShellLoaded message
* ApplicationController
    * handles ShellLoaded message and shows correct page