FROM nginxinc/nginx-unprivileged:alpine

WORKDIR /usr/share/nginx/html

# Copy only the static site assets, keeping the build context and image contents small.
COPY --chown=nginx:nginx index.html ./
COPY --chown=nginx:nginx img/ ./img/

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -q --spider http://127.0.0.1:8080/ || exit 1
