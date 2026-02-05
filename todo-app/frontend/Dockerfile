# Builder stage
FROM alpine AS builder
WORKDIR /src
COPY index.html .
COPY nginx.conf .

# Final stage
FROM nginx:alpine
# Install curl (for healthcheck) and create non‑root user
RUN apk add --no-cache curl && \
    addgroup -S appgroup && adduser -S -G appgroup appuser && \
    mkdir -p /usr/share/nginx/html && \
    chown -R appuser:appgroup /usr/share/nginx/html /etc/nginx

# Copy application files from builder
COPY --from=builder /src/index.html /usr/share/nginx/html/
COPY --from=builder /src/nginx.conf /etc/nginx/nginx.conf

# Run as non‑root user
USER appuser

# Expose non‑privileged port
EXPOSE 8080

# Healthcheck using curl
HEALTHCHECK --interval=30s --timeout=5s --start-period=5s CMD curl -f http://localhost:8080/ || exit 1