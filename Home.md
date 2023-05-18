## Basics
- ### Before starting python shell, make sure "python3.10 -m pip --version" and "python3.10 -m pipenv --version" work from command line
  This is basics, before doing anything check this. So if you are new to python and have fresh python3.10 installation, check that `python3.10 -m pip --version` does not return error `No module named pip`. If it does happen, you need to run bootstrap as a root like this: `curl -sS https://bootstrap.pypa.io/get-pip.py | python3.10`
  And now as a normal user run `pip install pipenv` and you should be able to run `python3.10 -m pipenv shell` without issues in working folder.

- ### Windows and path variable
  Issue with running `pipenv` (for example `pipenv --version`) on Windows is covered on this page: [[Windows Environment|Windows Environment]]

- ### Always first start python shell before running script
  Now that you are sure `pip` and `pipenv` work, after entering working folder from Windows CMD or Linux terminal, always first start python shell with `python3.10 -m pipenv shell`

## Use Chrome or Chromium
System browser is used for authentication and there's nothing you can do about it, you have to set default system browser to Chrome. Try others, but good luck.

## Google Photos API prerequisites
Make sure all parts of your Google Cloud project are configured:
1. [[Create Google Cloud Project|Create Google Cloud Project]]
2. [[Configure OAuth Consent Screen And Publish|Configure OAuth Consent Screen And Publish]]
3. [[Create OAuth Credentials|Create OAuth Credentials]]
