FROM node:20-slim
WORKDIR /app
RUN mkdir -p /app/data
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 8003
CMD ["npm", "start"]