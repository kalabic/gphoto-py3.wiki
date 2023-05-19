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
This is not an application from app store where publisher/developer of the app provides API tokens to be used, you are both the user and the publisher in this case.

Get familiar with Google's Cloud platform because Google Photos REST APIs the script is using require OAuth 2.0 authentication. Check official docs [Getting started with Google Photos REST APIs](https://developers.google.com/photos/library/guides/get-started) on how to be provided with **client id** and **client secret** to be stored in `auth/client_id.json`. Here are pages with steps with screenshots to make sure all parts of your Google Cloud project are configured:
1. - ### [[Create Google Cloud Project|Create Google Cloud Project]]
2. - ### [[Configure OAuth Consent Screen And Publish|Configure OAuth Consent Screen And Publish]]
3. - ### [[Create OAuth Credentials|Create OAuth Credentials]]

At last don't forget to update client id and client secret in `auth/client_id.json`. Authentication token will be saved in `auth/token.json`. It is possible to tell the script to use these files from different paths, but there is no need.

## Authenticate And Give Permissions
Assuming you are now in working python shell, `pipenv install` worked without issues and `client_id.json` is updated, the `gphoto.py` script is ready to run.

The first time `python gphoto.py --auth` is run (from python shell) [OAuth consent screen](https://support.google.com/cloud/answer/10311615) is opened in default system browser.
- Choose Google account for which photos will be uploaded.
- On second screen click "Show Advanced" and "Go to 'my project' (unsafe)".
- Select all options to give upload permissions to the script and continue.

With everything previously configured, authentication should work without issues and you are good to go to use the script without `--auth` argument any more. See [[example usage|Home#Example usage]] down below.

<p align="center">
  <img src="https://lh3.googleusercontent.com/0CeQjYCLTOBdlsHGBUVzKdExg1fe1IhuubgOwKrXCOgPzC8xIbxD54-p0nR87tsyHJBgKH6fbxucNDzUTCNhLoTv2kaSpdRyoxbdr-fsFlE7vtRzDCQ2uDiD4Lrwg8prLFVfH_PyCw=w0" alt=""/>
</p>

<p align="center">
  <img src="https://lh3.googleusercontent.com/pxlYMy9xhfLfE-F5LdDi58tjB-1fI21y8V7VpS22Ci0CZVtZcOCtIRccQtWMeo7hny66hqCABW3xraJEFxOGvFjT-vo_R4UAWSdUtfHbfO6z3Ldjd29_TOsPcKesQn3UgC5abyRxDg=w0" alt=""/>
</p>

<p align="center">
  <img src="https://lh3.googleusercontent.com/9c7f2c85_NVlEqfgu7Rk4GVYgoI2QHvx7ARlErcgNudXlhytNrEq6otlq9EPw4RAMYNlQMyA6oEzA-oBVtCmt8C-aqGqYxpvMYZTnO2ilVHJMxiAK8N0OsvNcyGRvXonh27jBx1myA=w0" alt=""/>
</p>

## Example usage
**NOTE:** Script can only upload to albums that it has created, it will automatically create a **NEW** album during first upload. It does not have permission to upload to albums user has created manually through Google Photos web page. Pay attention to "IS WRITABLE?" value when listing all albums using "--ls" option.

```
     Upload a photo: gphoto.py --up --album myalbum myphoto.jpeg
    List all albums: gphoto.py --ls
List items in album: gphoto.py --ls --album myalbum
```