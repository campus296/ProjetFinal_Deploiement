FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install --omit=dev

COPY app.js .
COPY setup.exe .

EXPOSE 3000

CMD ["npm", "start"]