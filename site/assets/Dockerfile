FROM nginx:1.27-alpine


# Copy custom nginx config
COPY nginx.conf /etc/nginx/conf.d/default.conf


# Copy site assets
COPY site/ /usr/share/nginx/html/


# Downloads are mounted in at run-time (read-only), but we can provide a default
# fallback demo file inside the image too if desired
# COPY downloads/ /usr/share/nginx/html/downloads/


# Healthcheck (simple TCP)
HEALTHCHECK --interval=30s --timeout=3s CMD nc -z 127.0.0.1 80 || exit 1
