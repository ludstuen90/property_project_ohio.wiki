The project has the ability to send projects through a proxy. This is beneficial so that the site we're scraping will think requests are coming from different computers.

We can set the proxy on or off by editing the USE_PROXY boolean in `scrapyohio\scrapyohio\settings.py` near the top of the file. If the value is set to `True`, requests will be passed through a proxy in the list. If set to `False,` requests will be processed as normal. 

Proxies can be added to the list at any time, so long as they follow the existing format -- one proxy per line. 

