# The dedicated server as Render runs it: the Linux build made by tools/publish.ps1, and the animations it needs.
FROM debian:bookworm-slim
WORKDIR /app
COPY moba /app/moba
COPY assets /app/assets
RUN chmod +x /app/moba
ENV RUST_LOG=warn,moba=info
CMD ["/app/moba", "--server"]
