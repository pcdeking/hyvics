FROM node:26-alpine 

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 5000

ENTRYPOINT ["node", "index.js"]