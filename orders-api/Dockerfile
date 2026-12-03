FROM golang:1.21-alpine AS builder
WORKDIR /app
RUN apk add --no-cache gcc musl-dev

# Copiamos solo el go.mod
COPY go.mod ./
RUN go mod download

# Copiamos el resto del código y permitimos que Go resuelva las dependencias internas
COPY . .
RUN go get github.com/mattn/go-sqlite3
RUN CGO_ENABLED=1 GOOS=linux go build -o orders-api .

FROM alpine:latest
WORKDIR /app
RUN apk add --no-cache sqlite-libs
RUN mkdir -p /app/data
COPY --from=builder /app/orders-api .
EXPOSE 8002
CMD ["./orders-api"]