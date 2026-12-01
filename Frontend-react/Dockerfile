# Build
FROM node:22-alpine AS build
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .

# URLs para el build (navegador accede al host local / compose).
ARG VITE_AUTH_SERVER=http://localhost:9000
ARG VITE_GATEWAY=http://localhost:8083
ARG VITE_REDIRECT_URI=http://localhost:5500/callback
ENV VITE_AUTH_SERVER=$VITE_AUTH_SERVER \
    VITE_GATEWAY=$VITE_GATEWAY \
    VITE_REDIRECT_URI=$VITE_REDIRECT_URI

RUN npm run build

# Servidor
FROM nginx:1.27-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

ENTRYPOINT ["nginx", "-g", "daemon off;"]
