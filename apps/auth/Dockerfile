FROM node:16.17.0 AS fnl_base_image
ENV PORT 8082
ENV NODE_ENV production
# bento-event-logging is a symlink into apps/event-logging, installed by the postinstall script
WORKDIR /usr/src/app/apps/auth
COPY apps/event-logging/package*.json ../event-logging/
COPY apps/auth/package*.json ./
RUN npm ci --only=production
COPY  --chown=node:node apps/event-logging ../event-logging
COPY  --chown=node:node apps/auth .
EXPOSE 8082
CMD [ "node", "./bin/www" ]
