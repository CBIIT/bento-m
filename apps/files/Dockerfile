FROM node:16.17.0 AS fnl_base_image
ENV PORT 8081
ENV NODE_ENV production
# bento-event-logging is a symlink into apps/event-logging, installed by the postinstall script
WORKDIR /usr/src/app/apps/files
COPY apps/event-logging/package*.json ../event-logging/
COPY apps/files/package*.json ./
RUN npm ci --only=production
COPY  --chown=node:node apps/event-logging ../event-logging
COPY  --chown=node:node apps/files .
EXPOSE 8081
CMD [ "node", "./bin/www" ]
