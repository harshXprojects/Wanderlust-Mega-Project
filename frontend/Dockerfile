
FROM node:26 AS frontend-builder
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

FROM node:26-slim

WORKDIR /app

COPY --from=frontend-builder /app .

COPY .env.docker .env.local

EXPOSE 5173

CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
