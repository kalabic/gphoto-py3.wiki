## Basics
**NOTE:** On Windows this check should not be necessary (to have issues with `pip`), but there are possible issues with `pipenv`, see down below.

(Linux, others): If you have fresh python3.10 installation, check that `python3.10 -m pip --version` does not return error `No module named pip`. If it does happen, you need to run bootstrap as a root like this: `curl -sS https://bootstrap.pypa.io/get-pip.py | python3.10`

And now as a normal user run `pip install pipenv` and you should be able to run `python3.10 -m pipenv shell` without issues in working folder.

## Path variable on Windows
Issue with running `pipenv` on Windows is covered on this page: [[Windows Environment|Windows Environment]]

## Google Photos API prerequisites
Make sure all these parts are configured, one by one:
1. [[Create Google Cloud Project|Create Google Cloud Project]]
2. [[Configure OAuth Consent Screen And Publish|Configure OAuth Consent Screen And Publish]]
3. [[Create OAuth Credentials|Create OAuth Credentials]]
