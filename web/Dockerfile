FROM golang:alpine AS build

WORKDIR /src

COPY dispatcher.go .

RUN CGO_ENABLED=0 go build -ldflags="-s -w" dispatcher.go

FROM alpine

WORKDIR /web

COPY --from=build /src/dispatcher .

COPY static/ ./static/

EXPOSE 80

CMD ["./dispatcher"]