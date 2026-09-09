# ---------- Stage 1: build ----------
FROM node:20-alpine AS build
WORKDIR /app

# Install deps first (better layer caching)
COPY package*.json ./
RUN npm ci

# Copy source and build TypeScript -> dist
COPY . .
RUN npm run build

# ---------- Stage 2: production runtime ----------
FROM node:20-alpine AS production
WORKDIR /app
ENV NODE_ENV=production

# Only install production deps
COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force

# Copy compiled output (and SQL migrations copied into dist by the build script)
COPY --from=build /app/dist ./dist

# Run as non-root user (node image ships a "node" user)
USER node

EXPOSE 3001

# Basic healthcheck hitting the API root (adjust path if you have /health)
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD node -e "require('http').get('http://127.0.0.1:3001/', r => process.exit(r.statusCode < 500 ? 0 : 1)).on('error', () => process.exit(1))"

CMD ["node", "dist/index.js"]
