_Minimalist CI/CD for your Gitea_

## What is it?
Tea Runner is a simple application that runs on a host and carries out actions whenever Gitea triggers it with a webhook. It's designed with minimalism in mind. It's much less capable than Gitlab pipelines or Github actions. But on the flip side, it's far easier to configure than Drone.

Out of the box, Tea Runner can:

* Copy newly committed files to a remote directory.
* Build a new Docker image on a remote host.

## Why should I care?
Maybe you run Gitea on a home network. You like the idea of automated deployments when you make changes to your repository, but setting up a full-blown CI/CD application like Jenkins or Drone seems like a lot of overhead for your simple needs.

Do GitOps with Tea Runner.

Commit a change to your website code and it's automatically rsync'd to your web server's root directory. Commit a change to your Dockerfile and a new image is automatically built for you.

Sound good to you? Keep reading.

## How do I get it running?
Tea Runner is available as a Docker container. This is the quickest and easiest way to get started.

Clone the repository and use docker-compose and the supplied [compose.yml](https://raw.githubusercontent.com/DavesCodeMusings/tea-runner/main/compose.yml) file to get it running.
 
You can also run it as a stand-alone app.

1. Make sure you have rsync and docker-community installed on your host.
2. Clone the tea-runner repo or copy the files locally.
3. Run pip -r requirements.txt
4. Run nohup tea-runner.py

Okay, it's running. Now what?

## Configuring Gitea
Tea Runner performs actions based on webhooks from Gitea. Here's a quick illustrated example of configuring a webhook to publish web content whenever the hello-www repository is changed.

First, create a hello-www repository in Gitea and add the sample [index.html](https://raw.githubusercontent.com/DavesCodeMusings/tea-runner/main/test/rsync/index.html) file to the repository.

Next, create a webhook.

Finally, test the webhook.

>### Things that can trip you up along the way
>Gitea won't send webhooks to just anyone. Your host has to be on the allowed hosts list. And if you use TLS with self-signed certificates, you may run into problems with verification.
>
> Two options can help you with that. Both require editing Gitea's app.ini file and appending a section for webhook.
