##### Build stage ######
FROM node:20-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci --only=production && npm cache clean --force

COPY . .

##### Production stage ######
FROM node:20-alpine AS production

WORKDIR /app

#Create non root user
RUN addgroup -g 1001 -S nodejs &&\
    adduser -u 1001 -S nodeuser

COPY --from=build --chown=nodeuser:nodejs /app /app/

USER nodeuser

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=30s --start-period=5s --retries=3 \
  CMD node -e "require('http').get('http://localhost:3000', (res) => { process.exit(res.statusCode === 200 ? 0 : 1) }).on('error', (e) => { process.exit(1) })"

CMD ["node", "index.js"]