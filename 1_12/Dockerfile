FROM ubuntu:24.04

WORKDIR /usr/src/app

# curl is needed to download the Node.js installer
RUN apt-get update && apt-get install -y curl

# Install Node 16, as the README says
RUN curl -sL https://deb.nodesource.com/setup_16.x | bash - && apt-get install -y nodejs

# Install dependencies first, so this layer is cached when only the code changes
COPY package*.json ./
RUN npm install

# Copy the rest of the code and build the static files
COPY . .
RUN npm run build

# Install the static file server
RUN npm install -g serve

EXPOSE 5001

CMD ["serve", "-s", "-l", "5001", "build"]