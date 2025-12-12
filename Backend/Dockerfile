FROM node:18

WORKDIR /app

COPY ./server.js .

RUN npm install express mysql2 cors body-parser csv-writer

RUN mkdir -p /app/data

EXPOSE 3000

CMD ["node", "server.js"]