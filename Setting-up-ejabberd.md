**Reference**  
https://help.ubuntu.com/community/SettingUpJabberServer  
https://www.digitalocean.com/community/tutorials/how-to-install-ejabberd-xmpp-server-on-ubuntu  

**Ports**  
5280 - Admin console  
5222 - XMPP Server  

**ejabberd BOSH Configurations**  
`  {5280, ejabberd_http, [`  
`                         %%{request_handlers,`  
`                         %% [`  
`                         %%  {["pub", "archive"], mod_http_fileserver}`  
`                         %% ]},`  
`                         %%captcha,`  
`                         http_bind,`  
`                         http_poll,`  
`                         web_admin`  
`                        ]}`  

and in modules section:  
`{mod_http_bind, []},`