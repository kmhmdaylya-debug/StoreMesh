FROM nginx:1.29-alpine
COPY index.html *.js *.css /usr/share/nginx/html/
COPY src/ /usr/share/nginx/html/src/
COPY station-icons/ /usr/share/nginx/html/station-icons/
EXPOSE 80
