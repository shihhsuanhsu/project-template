# Project Template

Version: 0.2.20

**NOTE:** Please do not modify this file.
Shih-Hsuan uses this file to track the project template version.

## Update log

### 0.2.20

- Create a `pyproject.toml` for specifying files to be ignored by `black` easier

### 0.2.19

- Fix a bug related to using `SUCCESS = True` to skip a build (targets were deleted)
- Update task graph code making it faster

### 0.2.18

- Fix bug related to storing MD5 hash (emitter executed too early)
- Used Gemini to help me write the docs

### 0.2.17

- Change decider from "MD5" to "content", because "MD5" is deprecated.

### 0.2.16

- Add a new feature to skip a build and directly mark it as successful
  - To skip a build, simply set the `SUCCESS` variable in the environment to `True` in the SCons script
  - Only works with the Python, Julia, Stata, and Matlab actions for now
- Update to Python 3.14
- Update packages version in the conda environment file
- **NOTE:** To use Python 3.14 with Stata, you need Stata 19 or later.
If you are using an older version of Stata, please stick to Python 3.13 or earlier.

### 0.2.15

- Add a new feature to store MD5

### 0.2.14

- Fix bugs and update colors again

### 0.2.13

- Update colors 

### 0.2.12

- Update slides template
- Add a `slides` task example
- Use `latexmk` instead of `lualatex` as the default latex compiler

### 0.2.11

- Rollback to Python 13 because `pystata` is not compatible with Python 14
  - A weird bug related to importing `sfi`

### 0.2.10

- Remove metadata from the `save_figure` function for PDF and HTML outputs
- Explicitly treat figures as binary files

### 0.2.9

- Update environment file to use Python 14 and SCons 4.10

### 0.2.8

- Remove unused functions
- Update packages in the conda environment file

### 0.2.7

- Use MD5 decider
- Improve handling for argument (escape spaces and allow for a non-list argument)

### 0.2.6

- Use `logs` dir

### 0.2.5

- Add sample code to download data from FRED

### 0.2.4

- Drop Pylnt related code (only use black)
- Simplify conda environment yaml file
    - Add `linearmodels`
    - Remove `scikit-learn`, `pep8`, `pylint`, and `sdmx1`
    - Remove `wget` (did not realize it does not support Windows)

### 0.2.2

- Improve docs

### 0.2.1

- Fix bugs related to task graph

### 0.2.0

- Clean up documentations

### 0.1.9

- Add more comments

### 0.1.8

- Replace `shutil.copy2` with system calls (attempt to deal with busy IO)

### 0.1.7

- Remove the project lock

### 0.1.6

- Add a lock to deal with busy IO when using LinkNow
- Did not test the lock on a Windows machine

### 0.1.5

- Disable default PDF scanner because it generates unnecessary warnings

### 0.1.4

- Run black to format code before build

### 0.1.3

- Store and summarize all SCons warnings at exit

### 0.1.2

- Report paths to log files if available in the build failure summary

### 0.1.1

- Add build failure summary
