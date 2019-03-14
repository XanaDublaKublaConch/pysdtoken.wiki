Welcome to the pysdtoken wiki!

The only information here right now is how to use stoken to generate fake tokens for dev/test work. Most of don't have admin access to the RSA servers that buy and issue tokens.

First, get [stoken](https://github.com/cernekee/stoken) for Linux or Mac. The Windows version apparently hasn't implemented --random, which is needed for the random token data in the fake token. 

Follow the instrctions to get it compiled and installed. Run ldconfig to update your lib searches.

You have to start with a template sdtid. I used the sample tpl.xml from the stoken example. My first attempts created tokens that crashed my windows soft token client, so you have to have add more fields in there apparently or it will choke. I made mine similar to what I was given at work and it loaded. I then modified the AddPin setting and it gave me a token that requires a PIN "login" to get to the passcode, which then rotates on screen. The one I use for work has no PIN input, so you just grab the tokencode from the soft token and prepend your PIN to the tokencode when logging in with 2FA.

A simple template looks like this:
[placeholder]

I'll update this a little more tomorrow.

