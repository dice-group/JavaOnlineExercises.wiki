## Process every notebook, even on timeouts

* Test, if everything is executed, even on timeouts  
  [TimeoutContinuationTest](https://github.com/dice-group/JavaOnlineExercises/tree/e6cf15dabd76faa25cd6aa778cef6799e18d9f75/examples/TimeoutContinuationTest)
* Original code:  
  https://github.com/jupyter/nbgrader/blob/v0.5.4/nbgrader/converters/autograde.py#L180
* Modification:  
  Insert a catch block to ignore errors

```
    def convert_single_notebook(self, notebook_filename):
        self.log.info("Sanitizing %s", notebook_filename)
        self._sanitizing = True
        self._init_preprocessors()
        super(Autograde, self).convert_single_notebook(notebook_filename)

        notebook_filename = os.path.join(self.writer.build_directory, os.path.basename(notebook_filename))
        self.log.info("Autograding %s", notebook_filename)
        self._sanitizing = False
        self._init_preprocessors()
        try:
            super(Autograde, self).convert_single_notebook(notebook_filename)
        except:
            self.log.error("Error while autograding %s", notebook_filename)
            pass
        finally:
            self._sanitizing = True
```


## Do not delete autograded directories on errors

* Original code:  
  https://github.com/jupyter/nbgrader/blob/v0.5.4/nbgrader/converters/base.py#L260
* Modification:  
  Comment out remove command

```
self.log.warning("NOT Removing failed assignment: {}".format(dest))
#self.log.warning("Removing failed assignment: {}".format(dest))
#rmtree(dest)
```



## Find code files

* `find / -name "autograde.py" | grep nbgrader`
* `find / -name "base.py" | grep nbgrader`
* on conda installations, the _lib_ path is used (not the _pkgs_ path)