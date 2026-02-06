FROM node:20-alpine

WORKDIR /app

# Install required build tools for bcrypt
RUN apk add --no-cache python3 make g++

# Copy package files first
COPY package*.json ./

# Install dependencies (bcrypt builds correctly now)
RUN npm install --build-from-source

# Copy rest of app
COPY . .

EXPOSE 4000

CMD ["npm", "start"]

