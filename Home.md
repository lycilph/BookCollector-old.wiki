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
    * Loads settings
* Show shell
    * When loaded send -> ShellLoaded message
* ApplicationController
    * handles ShellLoaded message and shows correct page
    * First page show is the start screen
* Start screen
    * Load all collections and extract the "description part" (ie. everything except the list of books)