FROM node:22-alpine AS frontend

WORKDIR /app

COPY frontend/package*.json ./

RUN npm ci

COPY frontend/ ./

RUN npm run build


FROM nginx:alpine

COPY --from=frontend /app/dist /var/www/frontend

COPY docker/nginx/default.conf /etc/nginx/conf.d/default.conf