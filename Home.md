## Basics
**NOTE:** On Windows this check should not be necessary (to have issues with `pip`), so skip to other prerequisites down below.

(Linux, others): If you have fresh python3.10 installation, check that `python3.10 -m pip --version` does not return error `No module named pip`. If it does happen, you need to run bootstrap as a root like this: `curl -sS https://bootstrap.pypa.io/get-pip.py | python3.10`

And now as a normal user run `pip install pipenv` and you should be able to run `python3.10 -m pipenv shell` without issues in working folder.

## Other prerequisites
Make sure all these parts are configured, one by one:
1. [[Windows Environment|Windows Environment]]
2. [[Create Google Cloud Project|Create Google Cloud Project]]
3. [[Configure OAuth Consent Screen And Publish|Configure OAuth Consent Screen And Publish]]
4. [[Create OAuth Credentials|Create OAuth Credentials]]
