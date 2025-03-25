# Docker configuration to create Tekton Results watcher image
FROM brew.registry.redhat.io/rh-osbs/openshift-golang-builder:v1.23 AS builder

WORKDIR /opt/app-root/src

COPY go.mod go.mod
COPY go.sum go.sum
COPY vendor/ vendor/
COPY cmd/ cmd/
COPY proto/ proto/
COPY pkg/ pkg/
COPY internal/ internal/

RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -a -o watcher cmd/watcher/main.go

FROM registry.access.redhat.com/ubi9-minimal:9.5

COPY --from=builder /opt/app-root/src/watcher /usr/local/bin/watcher

USER 65532:65532

ENTRYPOINT ["watcher"]
