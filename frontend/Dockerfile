
# Stage 1: Build React + TypeScript application
FROM node:22-alpine AS builder

WORKDIR /app

# Copy dependency manifests
COPY package*.json ./

# Install dependencies INCLUDING TypeScript and Vite
RUN npm install --include=dev

# Copy frontend source
COPY . .

# Clerk publishable key
# ARG VITE_CLERK_PUBLISHABLE_KEY
# ENV VITE_CLERK_PUBLISHABLE_KEY=${VITE_CLERK_PUBLISHABLE_KEY}

# Build TypeScript and Vite
RUN npm run build

# Stage 2: Serve with Nginx
FROM nginx:alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
