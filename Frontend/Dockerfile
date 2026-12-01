# Frontend estático (HTML/CSS/JS sin build) servido con nginx.
FROM nginx:1.27-alpine

COPY index.html css js /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

ENTRYPOINT ["nginx", "-g", "daemon off;"]
