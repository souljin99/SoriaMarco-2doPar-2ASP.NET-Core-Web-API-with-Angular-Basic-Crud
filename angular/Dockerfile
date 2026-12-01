FROM node:12 AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
ARG API_HOST=http://localhost:5000
RUN grep -rl "http://localhost:5000" src | xargs sed -i "s|http://localhost:5000|${API_HOST}|g"
RUN npx ng build

FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist/*/ /usr/share/nginx/html/
EXPOSE 80
