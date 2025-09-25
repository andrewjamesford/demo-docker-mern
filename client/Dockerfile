FROM node:18-alpine
WORKDIR /app
ENV CHOKIDAR_USEPOLLING=true
COPY package*.json ./
RUN ["npm", "install", "--force"]
COPY . .
EXPOSE 3000
ENTRYPOINT ["npm", "start"]