## OBSOLETE after last update of python script wrapper. To be deleted.

## Issue with running pipenv from Windows CMD
After you start python shell with `python -m pipenv shell` and `pipenv --version` or `pipenv install` returns that command is not recognized, you need to add path to `pipenv` into your user local "Path" variable. If this works for you, it means `pipenv` is already in your "Path" variable and there is no need to do these steps.

<p align="center">
  <img src="https://lh3.googleusercontent.com/pw/AJFCJaVQFsYYggBm6KdU7Xmzdftimlsp5clJSlJ4DxixP1Eorko3Po2LXFGGRrCAXcEFCthRn8UFgvo4a9MTj0dCv4hLPNx_IF_wFuqvfkuWQqrEb8780n0=w0" alt=""/>
</p>

## Editing "Path" variable on Windows
Open Control Panel and go to "User Accounts" -> your account, click "Change my environment variables":

<p align="center">
  <img src="https://lh3.googleusercontent.com/b5UuG9t18w9ItZtaZxG_trVU_Tv2NMs7y89T_hi8sHIKD_Pj6wVLhzL_F-YVIZY1jW89hh8J9yDrKER4JdbyOsY_HFGox2OTHy_Q0snGkquGiF2zvdDzJJTSG9lHJIutbjuFviKoXw=w0" alt=""/>
</p>


***

Edit "Path" variable:

<p align="center">
  <img src="https://lh3.googleusercontent.com/pZS0AumMNdyWIyWxnWK5xab9qUkDyfrebTRmYz4jkxGLMYPOfTWwo4QYx16fTq0YSLbbqjWZ8w0b7cflyV4NeL-T58HaKyHbAFj9thfgutsGcyfcGrzkR3BQrTZcSaSKXQZcu28bEg=w0" alt=""/>
</p>

***

Click "New" and add path to `pipenv`; `%USERPROFILE%\AppData\Roaming\Python\Python310\Scripts`:

<p align="center">
  <img src="https://lh3.googleusercontent.com/f5mOFp8GyZy9fadlfGG_HCcKqt53NtraAaMRv6HDxRh9tgHKyG2l6bJ-wmuDazFXSAKXM6KFzUmGqGIMf7C_RDIlbJ58GSpc_Pu2LsZ7j_UzulCa7kgtgM9zJwT2ufOcfaSFHhy_vg=w0" alt=""/>
</p>

