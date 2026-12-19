FROM node:26 AS backend-builder
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

RUN npm run test

FROM node:26-slim

WORKDIR /app
COPY --from=backend-builder /app .

COPY .env.docker .env

EXPOSE 8080

CMD ["npm", "start"]
