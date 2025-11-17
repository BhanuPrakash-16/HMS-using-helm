# Use an official Node.js runtime as the build stage
FROM node:20-alpine AS build

# Set working directory
WORKDIR /app

# Copy package.json and lock file
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy all files
COPY . .

# Build the app for production (assuming `npm run build` produces /dist)
RUN npm run build

# Use Nginx (or a lightweight web server) for the production image
FROM nginx:stable-alpine

# Remove default nginx static assets
RUN rm -rf /usr/share/nginx/html/*

# Copy build output to nginx html folder
COPY --from=build /app/dist /usr/share/nginx/html

# Expose port (standard HTTP port)
EXPOSE 80

# Start nginx in foreground
CMD ["nginx", "-g", "daemon off;"]
