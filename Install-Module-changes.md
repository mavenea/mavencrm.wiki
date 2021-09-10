The new install module includes the following features:

- new screen to choose modules to install

![modules_select0](https://user-images.githubusercontent.com/24714766/132816994-bffcb4c0-e74c-48ba-a8e2-0258cdd139b8.png)
- all installation information are collected and a process is spawned to kick off the installation. 

> the install is run in the background and therefore will never timeout.

> any errors that encountered will be shown on the same window.

> you may close the browser window and return back anytime. when you open the application again, it detects an install is in progress and will take you directly to the progress page.

> the progress is updated automatically with progress for each step during installation.

![ready0](https://user-images.githubusercontent.com/24714766/132817419-cfc535a0-49df-4cdf-9d26-af8d77b29fe3.png)

![install_in_progress0](https://user-images.githubusercontent.com/24714766/132816701-1bb55117-7923-4a63-887a-8c2152fdc3a2.png)

![complete0](https://user-images.githubusercontent.com/24714766/132817165-d101a56d-5a3b-4045-9dcf-9c621fbbacd7.png)

- The selected modules are installed. If an error is encountered during installation, the error message will be provided. If this happens, please open an issue with the error details. To retry the installation again, follow the following steps
1. empty the contents of config.inc.php
2. delete _install_request.inc.php from the install directory
3. restore the directory files.

> Note: currently it is not possible to install `Processes` module without installing all other modules because of dependencies. There are other variations also, so this is experimental at the moment. Next release of the install module would automatically detect dependencies and install them.
