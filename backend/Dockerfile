# Use official Node.js 20 image
FROM node:20-alpine

# Create and set working directory
WORKDIR /app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install project dependencies
RUN npm install

# Copy all project files
COPY . .

# Backend application port
EXPOSE 5000

# Start backend server
CMD ["npm", "start"]