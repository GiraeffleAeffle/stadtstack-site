FROM node:22-bookworm-slim@sha256:5ec23b7c622b00547753bc6ffd78085dd868a68aeb41c8e0a1418f033e13d96d
WORKDIR /app
ENV NODE_ENV=production PORT=8081 ADMIN_PORT=8082 CONTACT_STORE_DIR=/data/inbox
COPY package.json package-lock.json ./
# npm, npx and corepack are only needed for the install; the service runs with plain node, so they leave the image
# together with their bundled dependencies.
RUN npm ci --omit=dev --ignore-scripts --no-audit --no-fund && npm cache clean --force && \
    rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack \
        /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack
COPY src ./src
USER node
EXPOSE 8081 8082
CMD ["node", "src/server.mjs"]
