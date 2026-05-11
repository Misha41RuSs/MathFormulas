# ─── Frontend Dockerfile ────────────────────────────────────────────
# Uses nginx:alpine to serve static HTML/CSS/JS files.
# All /api/* requests are proxied to the backend service (see nginx.conf).

FROM nginx:1.25-alpine

# Remove default nginx config
RUN rm /etc/nginx/conf.d/default.conf

# Copy custom nginx config
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy all static frontend files to nginx web root
COPY index.html   /usr/share/nginx/html/
COPY src/         /usr/share/nginx/html/src/
COPY styles/      /usr/share/nginx/html/styles/

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
