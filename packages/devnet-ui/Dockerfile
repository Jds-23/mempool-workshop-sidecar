FROM oven/bun:1.2.23-alpine AS build
WORKDIR /usr/app
COPY . .
ARG VITE_EXPLORER_INSTANCES='[{"name":"FAEST devnet sidecar","url":"http://localhost:14337/rpc"}]'
ENV VITE_EXPLORER_INSTANCES=${VITE_EXPLORER_INSTANCES}
RUN bun install --frozen-lockfile --filter @skandha/devnet-ui
RUN cd packages/devnet-ui && bun run build:hosted

FROM nginx:1.27-alpine
COPY packages/devnet-ui/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /usr/app/packages/devnet-ui/dist /usr/share/nginx/html
EXPOSE 80
