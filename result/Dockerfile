FROM node:18-slim

WORKDIR /usr/local/app

RUN npm install -g nodemon

COPY package*.json ./
RUN npm ci && \
    npm cache clean --force && \
    mv /usr/local/app/node_modules /node_modules

COPY . .

# server.js reads PORT. DB settings come from POSTGRES_HOST, POSTGRES_USERNAME,
# POSTGRES_PASSWORD, POSTGRES_DB (defaults: db / postgres / postgres / postgres).
ENV PORT=4000
EXPOSE 4000

CMD ["node", "server.js"]
