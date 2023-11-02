# Common issues
## The docker desktop does not install
## The communication with docker desktop fails
## The DELiVR pipeline gives an error after pressing start
This can happen for a multitude of reasons:
* The docker installation does not give the current user the necessary rights to start the docker: Please contact your administrator in this case.
* Paths are not found: Please ensure that the paths are correct.
* Invalid parameter values in the config file: Please ensure that all parameters are in the valid range.    
## The Atlas alignment fails
## Plugin/Docker returns Runtime error
This is typically caused by an incorrect docker installation. Please reinstall the docker image.
## Plugin/Docker returns Maps error

# Best practices
## Do not use any empty spaces in your folder and file names
Spaces anywhere in the path (folder or file names) are a common source of errors when invoking the docker. Please ensure that the path contains no spaces.
## Do not open metrics csvs while the training is ongoing
The underlying docker populates the metrics csv file while training. Opening it in parallel can cause issues which freeze or stop the training. Only open the csv file after the training and testing has completed.
## How to manually register



