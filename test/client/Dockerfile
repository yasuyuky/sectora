FROM alpine:3.25.0

RUN apk add openssh ansible sshpass
COPY sshconfig /root/.ssh/config
RUN chmod -R 600 /root/.ssh
