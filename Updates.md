* Check the [Dockerfile](https://github.com/dice-group/nbgraderutils/blob/master/docker/Dockerfile) for new versions of the single software components.  
  If there are new versions, update the Dockerfile.  
  If there are no new versions, no new nbgraderutils version is required.
* Create the image and the container using the scripts in the [docker directory](https://github.com/dice-group/nbgraderutils/tree/master/docker).
* Login as _nbgadmin_. Execute the [TestFilesystem.ipynb](https://localhost:8000/user/nbgadmin/notebooks/tests/TestFilesystem.ipynb).
* Use the following steps to additionally copy and execute the filesystem test as _nbguser_.
* Execution time test:
  * Create an assignment using [AssignmentAdministration.ipynb](https://localhost:8000/user/nbgadmin/notebooks/AssignmentAdministration.ipynb).
  * Duplicate TestTime.ipynb in the [tests folder](https://localhost:8000/user/nbgadmin/tree/tests).  
  * Move the duplicated file into the created assignments directory, e.g. _/source/Example_
  * Generate and release the assignment.
  * Login as nbguser, submit the assignment.
  * As nbgadmin, the autograding process should be successful.  
    Depending on the variable _testShouldPass_, the **score** should be 0 or 1.
  * Repreat the steps, but set _testShouldPass_ to true (or false).
* Check kernel (notebooks) shutdown after 20 minutes. (Green icons become gray.)
* Check server shutdown after 60 minutes in the [admin view](https://localhost:8000/hub/admin).