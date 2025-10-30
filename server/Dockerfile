# Use official Node LTS image
FROM node:18

# Create app directory
WORKDIR /usr/src/app

# Copy package files and install dependencies
COPY package*.json ./
RUN npm install --production

# Copy all source code
COPY . .

# Expose port (Cloud Run expects 8080)
EXPOSE 8080

# Start command
CMD ["npm", "start"]
