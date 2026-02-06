# ---------- BUILD STAGE ----------
FROM node:18-slim AS build

WORKDIR /app

# Copy package files and install dependencies
COPY package*.json ./
RUN npm install

# Copy the rest of the application
COPY . .

# Ensure binaries are executable
RUN chmod +x node_modules/.bin/*

# Build using npm script
RUN npm run build

# ---------- PRODUCTION STAGE ----------
FROM nginx:alpine

# Copy built files from the build stage
COPY --from=build /app/dist /usr/share/nginx/html

# Expose the desired port
EXPOSE 81

# Start Nginx
CMD ["nginx", "-g", "daemon off;"]

