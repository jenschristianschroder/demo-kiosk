FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY tsconfig*.json vite.config.ts index.html ./
COPY src ./src
COPY public ./public
RUN npm run build

FROM mcr.microsoft.com/azurelinux/base/nginx:1.30.6-2-azl3.0.20261120
RUN version="$(rpm -q --qf '%{VERSION}-%{RELEASE}' nginx)" \
    && comparison="$(rpm --eval "%{lua:print(rpm.vercmp('$version', '1.30.6-2'))}")" \
    && { [ "$comparison" -ge 0 ] || { echo "NGINX package $version is older than 1.30.6-2" >&2; exit 1; }; } \
    && nginx -v \
    && mkdir -p /etc/nginx/conf.d /usr/share/nginx/html \
    && sed -i 's|include /etc/nginx/nginx.conf.default;|include /etc/nginx/conf.d/*.conf;|' /etc/nginx/nginx.conf \
    && grep -q 'include /etc/nginx/conf.d/\*.conf;' /etc/nginx/nginx.conf \
    && ln -sf /dev/stdout /var/log/nginx/access.log \
    && ln -sf /dev/stderr /var/log/nginx/error.log
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /tmp/default.conf.template
EXPOSE 80
ENV API_BACKEND_URL=http://registry-api:3001
CMD ["bash", "-c", "template=$(< /tmp/default.conf.template) && printf '%s\\n' \"${template//\\$\\{API_BACKEND_URL\\}/\"$API_BACKEND_URL\"}\" > /etc/nginx/conf.d/default.conf && exec nginx -g 'daemon off;'"]
