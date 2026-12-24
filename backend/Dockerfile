# Single-stage: build and run the Go binary from the same golang image.
# (No multi-stage yet — slimming the final image comes later in the course.)
FROM dhi.io/golang:1-debian13-dev AS builder

WORKDIR /app

# Download deps first for better layer caching.
COPY go.mod go.sum ./
RUN go get golang.org/x/crypto@latest golang.org/x/net@latest && \
    go mod tidy && \
    go mod download

# Build the binary.
COPY . .
RUN CGO_ENABLED=0 go build -o devboard-backend .

FROM dhi.io/golang:1-alpine

WORKDIR /app

COPY --from=builder --chown=65532:65532 --chmod=755 /app/devboard-backend ./devboard-backend

#RUN chmod +X ./devboard-backend

USER nonroot

EXPOSE 8080

ENTRYPOINT ["./devboard-backend"]
