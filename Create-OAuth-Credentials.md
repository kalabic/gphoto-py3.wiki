***

Go to "APIs & Services" > "Credentials", click "Create credentials":

<p align="center">
  <img src="https://lh3.googleusercontent.com/BJEgb29iNTDuITgo5k3eXmt1SDWsacDlk_b6odOIfNoF5zgB6rk7lmIG9dI4fptNOyvQJ2OxyuQ1fM6I-afbeubKtVM6W_XLjm1gzAKT1CfugBTgYkd7wKbaNuICX6x2w_bTHxF2uw=w0" alt=""/>
</p>

***

Select "OAuth client ID":

<p align="center">
  <img src="https://lh3.googleusercontent.com/wTXgxdtwT5759G3lgm92BwHXvofcdyryXkdDlcj_SA8Z3Nqw2QympTG_m9fWNEmPLzkCoY1RRjJBJ8-7jUZ_6ZRTxnbUDX-64ym4tsJlULC4bt8d8jzTEc_xm-ytxCrWmz7_Sju2OA=w0" alt=""/>
</p>

***

Select "Desktop app". Give it some name, it will not be presented to user, this is just for you in Google Console.

<p align="center">
  <img src="https://lh3.googleusercontent.com/pw/AJFCJaXmsAI1RTDhV5kLwTSnEAjzFwDLXndW7JLeJF5zBlaQWMQk6vDID25sZTCYbHQLC1yD35tljYkb7ghHumpq5IzEEG8lQOFwGMXJt72lkF9Bl_89i5Y=w0" alt=""/>
</p>

***

Now download credentials json file or copy/paste client ID and client secret from web page and replace default values inside `~/.config/gphoto-py3/client_is.json`.

<p align="center">
  <img src="https://lh3.googleusercontent.com/RfCwv938vh1CUBKzlHKCif6z2k-gv91PMC3-tAqrhhEzmvVsvsvg9Ra9DgwA8fvzkzUzwafV2S82MKU9eIaL51Wi7uoE0LcxUhZTKOm7uRbqCMeN_8_kSVzUruMI6THDZj4vDFqxdA=w0" alt=""/>
</p>

***

With everything configured, script is finally ready to [[authenticate|Home#Authenticate And Give Permissions]] and use Google Photo APIs. See [[example usage|Home#Example usage]].

<p align="center">
  <img src="https://lh3.googleusercontent.com/pw/AJFCJaXc2JF2O5cM4mf9FSCnvJY0VqgtS-ewPqPvalgnuZiFt7dVI4YzjNPTQVpA1TTs3MocrKxDHHP_Z-wYPLC3ru1rBnlRXjLLm17BsSRzCl6HVyllVs8=w0" alt=""/>
</p>

Next: [[Authenticate And Give Permissions|Home#Authenticate And Give Permissions]]
