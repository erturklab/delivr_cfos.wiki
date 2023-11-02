# Common issues
## The docker desktop does not install
## The communication with docker desktop fails
## The DELiVR pipeline gives an error after pressing start
## The Atlas alignment fails
## Plugin/Docker returns Runtime error
## Plugin/Docker returns Maps error

# Best practices
## Do not use any empty spaces in your folder and file names
Spaces anywhere in the path (folder or file names) are a common source of errors when invoking the docker. Please ensure that the path contains no spaces.
## Do not open metrics csvs while the training is ongoing
The underlying docker populates the metrics csv file while training. Opening it in parallel can cause issues which freeze or stop the training. Only open the csv file after the training and testing has completed.
## How to manually register



