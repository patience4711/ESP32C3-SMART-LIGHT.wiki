For security reasons the folowing things are noteworthy.

The menu is only accessable by the administrator, and only from within the home network.
To determine whether a request comes from remote, the securityLevel variable is used. When f.i. this is 6, the first 6 characters of the ip should match with the ip of your routers ip (e.g. 192.16). Else the request is considered to be from remote and refused.

Someone who only has the user password has only access the the mainpage and cannot edit settings.

