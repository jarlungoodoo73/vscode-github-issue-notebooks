# Quick Fix: Multi-Architecture Docker Build Error

## The Problem
```
dpkg: error processing archive /tmp/session-manager-plugin.deb (--install):
 package architecture (amd64) does not match system (arm64)
```

## The Cause
Hardcoded architecture in package download URL:
```dockerfile
# ❌ WRONG - Always downloads AMD64
RUN curl "https://s3.amazonaws.com/.../ubuntu_64bit/session-manager-plugin.deb"
```

## The Fix
Use Docker's `TARGETPLATFORM` build argument:
```dockerfile
# ✅ CORRECT - Downloads appropriate architecture
ARG TARGETPLATFORM

RUN if [ "$TARGETPLATFORM" = "linux/amd64" ]; then \
        URL="https://s3.amazonaws.com/.../ubuntu_64bit/session-manager-plugin.deb"; \
    elif [ "$TARGETPLATFORM" = "linux/arm64" ]; then \
        URL="https://s3.amazonaws.com/.../ubuntu_arm64/session-manager-plugin.deb"; \
    else \
        echo "Unsupported platform: $TARGETPLATFORM"; exit 1; \
    fi && \
    curl "$URL" -o "/tmp/session-manager-plugin.deb" && \
    dpkg -i "/tmp/session-manager-plugin.deb"
```

## Testing
```bash
docker buildx build --platform linux/amd64,linux/arm64 .
```

---

**Reference**: [xpipe-webtop build failure](https://github.com/xpipe-io/xpipe-webtop/actions/runs/20578223451/job/59099982309)

**Full Documentation**: See [docs/multi-architecture-docker-builds.md](./multi-architecture-docker-builds.md)
