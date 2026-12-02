FROM jenkins/jenkins:lts

USER root

RUN apt-get update && apt-get install -y \
    python3 \
    python3-pip \
    python3-venv \
    docker.io \
    && apt-get clean

RUN python3 -m pip install pytest --break-system-packages

USER jenkins