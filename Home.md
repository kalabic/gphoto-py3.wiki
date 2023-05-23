## gphotopy
- ### Wrapper for `gphoto.py`
  Add its directory to `PATH` and use with the same command line arguments like `gphoto.py` (see help: `gphotopy -h`). It can be used from any folder on the system, since it always activates Python virtual environment inside source directory where it was installed.

## gphoto.py
- ### Python script that can be run with or without Python virtual environment
  Not recommended, but if you choose you can run script directly, with or without Python virtual environments.

**NOTE:** Before you can use virtual environment, you need to explicitly activate it:
- On Unix or MacOS, using the bash shell: `source /path/to/venv/bin/activate`
- On Unix or MacOS, using the csh shell: `source /path/to/venv/bin/activate.csh`
- On Unix or MacOS, using the fish shell: `source /path/to/venv/bin/activate.fish`
- On Windows using the Command Prompt: `path\to\venv\Scripts\activate.bat`
- On Windows using PowerShell: `path\to\venv\Scripts\Activate.ps1`

## Use Chrome or Chromium
System browser is used for authentication and there's nothing you can do about it, you have to set default system browser to Chrome. Try others, but good luck.

## Google Photos API prerequisites
This is not an application from app store where publisher/developer of the app provides API tokens to be used, you are both the user and the publisher in this case.

Get familiar with Google's Cloud platform because Google Photos REST APIs the script is using require OAuth 2.0 authentication. Check official docs [Getting started with Google Photos REST APIs](https://developers.google.com/photos/library/guides/get-started) on how to be provided with **client id** and **client secret** to be stored in `~/.config/gphoto-py3/client_id.json`. Here are pages with steps with screenshots to make sure all parts of your Google Cloud project are configured:
1. - ### [[Create Google Cloud Project|Create Google Cloud Project]]
2. - ### [[Configure OAuth Consent Screen And Publish|Configure OAuth Consent Screen And Publish]]
3. - ### [[Create OAuth Credentials|Create OAuth Credentials]]

At last don't forget to update client id and client secret in `~/.config/gphoto-py3/client_id.json`. Authentication token will be saved in `~/.config/gphoto-py3/token.json`. It is possible to tell the script to use these files from different paths, but there is no need.

## Authenticate And Give Permissions

The first time `gphotopy --auth` is run [OAuth consent screen](https://support.google.com/cloud/answer/10311615) is opened in default system browser.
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
     Upload a photo: gphotopy --up --album myalbum myphoto.jpeg
    List all albums: gphotopy --ls
List items in album: gphotopy --ls --album myalbum
```