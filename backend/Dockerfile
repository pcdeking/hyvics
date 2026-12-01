FROM node:26-alpine As backend

WORKDIR /build

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

# production stage
FROM node:26-alpine
WORKDIR /app

COPY --from=backend /build/dist /app

EXPOSE 5000

ENTRYPOINT ["node", "index.js"]