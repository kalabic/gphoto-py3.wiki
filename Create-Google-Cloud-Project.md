
***

To be able to use Google Photos APIs from the script, there needs to exist Google Cloud project managing access to Google's server APIs. If you have never used Google Cloud services before and find yourself with empty dashboard, go on and click "Create Project" to create your first project:

**NOTE:** If you already have a project, click on "APIs & Services" below "Quick Start" on dashboard of selected project.

(Go to: [Google Cloud Console](https://console.cloud.google.com))

<p align="center">
  <img src="https://lh3.googleusercontent.com/-W3NC9_Ad8uksHVomuAmNU8UW_I_xZgsiPCoXSJgmblxPBHtaF2tHH33k1_LkrszfL_oWTh3-g5r1sX3wAnSguWe5hpf0-IHxYdYEHJ1OnWqEAv9mm2WMeJYZeT8X8jkJk6NF2954Q=w0" alt=""/>
</p>


***

Give it a name, there is no need to edit organization name, and click "Create":

<p align="center">
  <img src="https://lh3.googleusercontent.com/hKWdF9W0zSFxkpzmGH7ft5_YResnlPJ33uItzNtMMR9vWQb4xD3N1F1v68KgRKUD7BAYGRzNaC1SMD_UYIImOR-NeK8C_IT28Oc0fHUyRGElqY1aDe87ZTCAv__glYiwGs5xyA83Hg=w0" alt=""/>
</p>


***

You should find yourself with fresh project dashboard like this one. Now it is necessary to tell which Google APIs are going to be enabled for this project, since for the start none are enabled. Click on "Go to APIs overview":

<p align="center">
  <img src="https://lh3.googleusercontent.com/nTVU94rdBjAXRKSUhh6aG8yNd4n8-KXb5ZflsqEcuEvK-kNK5lhMJkDS0B57YQ6qGpcPy5DRAlY-aYyPWpxs2UczEmcS1rjOIvmXGCPeGtPHhrhoNYb_9XLAUA6troO4fY0E_zlosg=w0" alt=""/>
</p>


***

API library has a search box, use it to find Photo Library API:

<p align="center">
  <img src="https://lh3.googleusercontent.com/FqxSQYXo4oLl4VQDlt0LWzehPP8DtQIjqIa5U7W9q90mqrfZv18nS8DR-0KQ9ByzrSdIsBxh_jdeB8W1E04tX0yaP34wsZmowK-I1o5ulh4LDvcv56Hf6qKDZc66AL8z14I3b6OwyA=w0" alt=""/>
</p>


***

And enable it:

<p align="center">
  <img src="https://lh3.googleusercontent.com/HESJYuaYVH8nM88TXx1TjQhHSyZR8E6m6ysuUCGb5Mq2jM5-maOMUWq7Qgy6B4FtzQbVtwkBKO4wy-VL0RP8nFgHlTg_av4p85IjcOhaptXiwvenfgoQKIuV-sT73I3EWLVoXkF5Tw=w0" alt=""/>
</p>


***

Google Photo API is now enabled for the project. Continue to [[next part|Configure OAuth Consent Screen And Publish]] to configure the first step of authentication that is triggered when script starts using APIs, and that is consent screen opened in default system browser.

<p align="center">
  <img src="https://lh3.googleusercontent.com/pw/AJFCJaVtferWfw4dpjAGiDjFa5BwrBam-wPhpD1VDdD6Kgk0i0rECqpbDIIna1EPdX0YQDRVgBWPoO9q2LGvHOpORDNd13Eqfvs9iwVTfBFaiWuXUX99JBc=w0" alt=""/>
</p>

Next: [[Configure OAuth Consent Screen And Publish|Configure OAuth Consent Screen And Publish]]