# ---------- Stage 1: build ----------
FROM node:20-alpine AS build
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

# Vite reads VITE_* vars at build time and bakes them into the bundle.
# Override at build time with: --build-arg VITE_API_URL=https://your-backend/api/v1
ARG VITE_API_URL=http://127.0.0.1:3001/api/v1
ARG VITE_DEV_API=http://127.0.0.1:3001
ENV VITE_API_URL=$VITE_API_URL
ENV VITE_DEV_API=$VITE_DEV_API

RUN npm run build

# ---------- Stage 2: serve with nginx ----------
FROM nginx:1.27-alpine AS production

# SPA-friendly nginx config (client-side routing fallback to index.html)
COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -qO- http://127.0.0.1:80 >/dev/null 2>&1 || exit 1

CMD ["nginx", "-g", "daemon off;"]

