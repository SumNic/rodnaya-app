# FROM node:alpine As dev
FROM node:24-alpine as dev

WORKDIR /app

COPY package*.json ./

RUN yarn install --frozen-lockfile --production=false

COPY . .

RUN yarn build

FROM node:24-alpine as prod

WORKDIR /app

COPY --from=dev /app/dist ./dist
COPY --from=dev /app/node_modules ./node_modules
COPY --from=dev /app/package.json ./
COPY --from=dev /app/sequelize.config.js ./
COPY --from=dev /app/migrations ./migrations

EXPOSE 5000

CMD ["node", "dist/main"]