FROM ubuntu:bionic

LABEL maintainer="sivakesava@cs.ucla.edu"

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install sudo

RUN apt-get install -y \
    apt-transport-https \
    software-properties-common \
    wget \
    vim

RUN apt-add-repository ppa:git-core/ppa && \
    apt-get update && \
    apt-get install -y git

ENV HOME /home/ferret/

RUN adduser --disabled-password --home $HOME --shell /bin/bash --gecos '' ferret && \
    echo 'ferret ALL=(ALL) NOPASSWD:ALL' >>/etc/sudoers && \
    su ferret

USER ferret

WORKDIR $HOME

RUN wget https://packages.microsoft.com/config/ubuntu/20.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb

RUN sudo dpkg -i packages-microsoft-prod.deb

RUN sudo apt-get update 

RUN sudo apt-get install -y dotnet-sdk-5.0

RUN rm packages-microsoft-prod.deb

WORKDIR $HOME/ 

# RUN sudo chown -R ferret:ferret /tmp/NuGetScratch/
# Run eternal loop
# CMD ["/bin/bash", "-c", "while :; do sleep 10; done"]