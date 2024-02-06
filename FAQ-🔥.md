# I can't connect to my Spoolman instance. I'm running HomeAssistant in a docker container

If you tried to use a local DNS name (i.e. http://my-pretty-instance/) the chances are high Home Assistant couldn't find this DNS name. To circumvent this, please try to connect via IP (i.e. http://192.168.1.10/). If you want to access by local DNS name, you have to ensure the Docker Container knows your local DNS server and can get resolved ip addresses for that particular DNS host. 

You can try the DNS resolving by connecting to your container interactivly and execute a simple ping on your desired host with DNS name and/or ip.
https://www.letscloud.io/community/how-to-launch-a-docker-container-with-an-interactive-shell

If that fails, you have to fix your docker container. This issue can have several causes. Unfortunately you have to use google and search for solutions that fits your docker/network settings.
