# Stage 1: Build the production bundle
FROM node:20-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci --legacy-peer-deps

COPY . .
RUN npm run build

# Stage 2: Serve only the built /dist folder (No node_modules = 0 Node CVEs!)
FROM nginx:1.27-alpine

# OS पॅकेजेस अपडेट करा
RUN apk update && apk upgrade --no-cache

# Nginx ला पोर्ट 4173 वर आणि non-root युजरने चालवण्यासाठी सेटअप करा
RUN sed -i 's/listen  *80;/listen 4173;/g' /etc/nginx/conf.d/default.conf && \
    sed -i 's|/var/run/nginx.pid|/tmp/nginx.pid|g' /etc/nginx/nginx.conf && \
    chown -R nginx:nginx /var/cache/nginx /var/log/nginx /etc/nginx/conf.d

# फक्त तयार झालेला dist फोल्डर कॉपी करा (node_modules येणार नाहीत)
COPY --from=builder /app/dist /usr/share/nginx/html

USER nginx

EXPOSE 4173

CMD ["nginx", "-g", "daemon off;"]
