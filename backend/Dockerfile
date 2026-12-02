FROM node:26-alpine AS backend

WORKDIR /app

COPY package*.json ./
RUN npm install --omit=dev

COPY . .
#RUN npm run build

# production stage
#FROM node:26-alpine
#WORKDIR /app

# install production dependencies
#COPY package*.json ./
#RUN npm install --omit=dev

# copy built files from the backend stage
#COPY --from=backend /app/dist ./app

EXPOSE 5000

ENTRYPOINT ["node", "src/index.js"]