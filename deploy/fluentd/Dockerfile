FROM fluent/fluentd:v1.16-debian-1
USER root
RUN apt-get update && apt-get install -y netcat-openbsd && rm -rf /var/lib/apt/lists/*
RUN gem install elasticsearch -v 8.18.0 --no-document
RUN gem install fluent-plugin-elasticsearch -v 4.4.1 --no-document
USER fluent