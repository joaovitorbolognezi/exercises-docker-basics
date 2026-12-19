FROM ubuntu

WORKDIR /usr/src/app

COPY . ./

EXPOSE 5001

RUN apt-get update && \
    apt-get install -y curl && \
    curl -sL https://deb.nodesource.com/setup_16.x | bash && \
    apt-get install -y nodejs && \
    npm install && \
    npm run build && \
    npm install -g serve

CMD ["serve", "-s", "-l", "5001", "build"]
