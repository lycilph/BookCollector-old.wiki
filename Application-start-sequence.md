* Application - OnStartup
* Configure services (Automapper, dependency injection, logging)
* Initialize application controller
    * Loads settings
* Show shell
    * When loaded send -> ShellLoaded message
* ApplicationController
    * handles ShellLoaded message and shows correct page
    * First page show is the collections screen or the books screen
* Collection screen
    * Load all collections and extract the "description part" (ie. everything except the list of books)
    * Get last collection filename from settings