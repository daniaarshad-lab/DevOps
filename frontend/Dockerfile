# ---------- BUILD STAGE ----------
FROM node:18-slim AS build

WORKDIR /app

# Copy package files and install dependencies
COPY package*.json ./
RUN npm install

# Copy the rest of the app
COPY . .

# Ensure binaries are executable
RUN chmod +x node_modules/.bin/*

# Build the app
RUN npm run build

# ---------- PRODUCTION STAGE ----------
FROM nginx:alpine

# Copy the built files from the build stage to Nginx
COPY --from=build /app/dist /usr/share/nginx/html

# Expose port 80
EXPOSE 80

# Start Nginx in the foreground
CMD ["nginx", "-g", "daemon off;"]

