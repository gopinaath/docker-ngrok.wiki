Set up for Alexa debugging on Mac:

$ docker build . -t gopinaath/docker-ngrok 

$ docker run --rm -it -p 127.0.0.1:4040:4040 -p 127.0.0.1:9090:9090 -e NGROK_AUTH=<<>> -e NGROK_DEBUG=debug -e NGROK_PORT=host.docker.internal:9090 --name local_webserver_ngrok  gopinaath/docker-ngrok 
