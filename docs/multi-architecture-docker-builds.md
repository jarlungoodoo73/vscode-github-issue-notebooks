# Multi-Architecture Docker Build Guide

## Problem Statement

Reference: [xpipe-webtop GitHub Actions Failure](https://github.com/xpipe-io/xpipe-webtop/actions/runs/20578223451/job/59099982309)

### The Issue

When building Docker images for multiple architectures (e.g., `linux/amd64` and `linux/arm64`), a common error occurs when architecture-specific packages are hardcoded:

```
dpkg: error processing archive /tmp/session-manager-plugin.deb (--install):
 package architecture (amd64) does not match system (arm64)
```

This error happens when:
1. A Dockerfile is designed to build for multiple platforms (amd64 and arm64)
2. The Dockerfile downloads an architecture-specific package (e.g., a `.deb` file)
3. The download URL is hardcoded for a single architecture (e.g., `ubuntu_64bit`)
4. The build fails on the non-matching architecture (e.g., arm64)

### Root Cause Analysis

In the referenced failure, the problematic code was:

```dockerfile
RUN echo "**** aws ssm ****" && \
    curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb" -o "/tmp/session-manager-plugin.deb" && \
    sudo dpkg -i "/tmp/session-manager-plugin.deb" && \
    rm -rf "/tmp/aws" "/tmp/session-manager-plugin.deb"
```

**Problem**: The URL `ubuntu_64bit` is hardcoded, which always downloads the AMD64 package regardless of the target platform.

When Docker Buildx tries to build this for `linux/arm64`, it:
1. Emulates an ARM64 environment using QEMU
2. Downloads the AMD64 package (because the URL is hardcoded)
3. Attempts to install an AMD64 package on an ARM64 system
4. Fails with architecture mismatch error

## The Solution

### 1. Use Docker's TARGETPLATFORM Argument

Docker Buildx automatically provides build arguments that you can use to detect the target architecture:

- `TARGETPLATFORM`: The platform of the build result (e.g., `linux/amd64`, `linux/arm64`)
- `BUILDPLATFORM`: The platform of the node performing the build
- `TARGETOS`: OS component of TARGETPLATFORM
- `TARGETARCH`: Architecture component of TARGETPLATFORM

### 2. Implement Conditional Logic

Use shell conditional statements to select the appropriate package for each architecture:

```dockerfile
ARG TARGETPLATFORM

RUN echo "**** aws ssm ****" && \
    if [ "$TARGETPLATFORM" = "linux/amd64" ]; then \
        SSM_URL="https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb"; \
    elif [ "$TARGETPLATFORM" = "linux/arm64" ]; then \
        SSM_URL="https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_arm64/session-manager-plugin.deb"; \
    else \
        echo "Unsupported platform: $TARGETPLATFORM"; \
        exit 1; \
    fi && \
    curl "$SSM_URL" -o "/tmp/session-manager-plugin.deb" && \
    sudo dpkg -i "/tmp/session-manager-plugin.deb" && \
    rm -f "/tmp/session-manager-plugin.deb"
```

### 3. Set Up GitHub Actions Properly

Your GitHub Actions workflow needs to:

1. Set up QEMU for cross-platform emulation
2. Set up Docker Buildx
3. Specify multiple platforms in the build command

Example workflow:

```yaml
- name: Set up QEMU
  uses: docker/setup-qemu-action@v3

- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v3

- name: Build and push Docker image
  uses: docker/build-push-action@v5
  with:
    context: .
    platforms: linux/amd64,linux/arm64
    push: true
    tags: ${{ steps.meta.outputs.tags }}
```

## Common Architecture-Specific Packages

Many popular tools require architecture-specific downloads:

### AWS Session Manager Plugin
- AMD64: `ubuntu_64bit/session-manager-plugin.deb`
- ARM64: `ubuntu_arm64/session-manager-plugin.deb`

### VS Code
- AMD64: `linux-deb-x64`
- ARM64: `linux-deb-arm64`

### kubectl
- AMD64: `bin/linux/amd64/kubectl`
- ARM64: `bin/linux/arm64/kubectl`

### Node.js Binaries
- AMD64: `x64` or `x86_64`
- ARM64: `arm64` or `aarch64`

## Testing Multi-Architecture Builds

### Local Testing

```bash
# Build for specific platform
docker buildx build --platform linux/amd64 -t myimage:amd64 .
docker buildx build --platform linux/arm64 -t myimage:arm64 .

# Build for multiple platforms
docker buildx build --platform linux/amd64,linux/arm64 -t myimage:latest .
```

### Debugging Tips

1. **Print platform information** during build:
   ```dockerfile
   RUN echo "Building for: $TARGETPLATFORM"
   ```

2. **Verify package architecture** before installation:
   ```dockerfile
   RUN dpkg --info /tmp/package.deb | grep Architecture
   ```

3. **Test on actual hardware** when possible:
   - Use GitHub Actions runners with ARM64 support
   - Use cloud instances with ARM64 CPUs
   - Use Apple Silicon Macs for ARM64 testing

## Best Practices

1. **Always declare TARGETPLATFORM**:
   ```dockerfile
   ARG TARGETPLATFORM
   ```

2. **Use consistent architecture naming**:
   - Be aware that different vendors use different terms
   - Document the mapping for your specific packages

3. **Provide error messages for unsupported platforms**:
   ```dockerfile
   else
       echo "Unsupported platform: $TARGETPLATFORM"
       exit 1
   fi
   ```

4. **Consider using buildx bake** for complex multi-platform builds:
   ```json
   {
     "target": {
       "default": {
         "platforms": ["linux/amd64", "linux/arm64"]
       }
     }
   }
   ```

5. **Cache appropriately**:
   ```yaml
   cache-from: type=gha
   cache-to: type=gha,mode=max
   ```

## Common Pitfalls

### ❌ Don't Do This

```dockerfile
# Hardcoded architecture
RUN curl "https://example.com/package-amd64.deb" -o package.deb

# Assuming uname works correctly in cross-compilation
RUN ARCH=$(uname -m) && curl "https://example.com/package-${ARCH}.deb"

# Not handling all target platforms
RUN if [ "$TARGETPLATFORM" = "linux/amd64" ]; then \
        URL="..."; \
    fi
# This leaves URL undefined for other platforms!
```

### ✅ Do This

```dockerfile
# Use TARGETPLATFORM with proper conditionals
ARG TARGETPLATFORM
RUN if [ "$TARGETPLATFORM" = "linux/amd64" ]; then
        URL="https://example.com/package-amd64.deb"
    elif [ "$TARGETPLATFORM" = "linux/arm64" ]; then
        URL="https://example.com/package-arm64.deb"
    else
        echo "Unsupported: $TARGETPLATFORM"; exit 1
    fi && \
    curl "$URL" -o package.deb

# Or use TARGETARCH for simpler cases
ARG TARGETARCH
RUN curl "https://example.com/package-${TARGETARCH}.deb" -o package.deb
```

## Additional Resources

- [Docker Buildx Documentation](https://docs.docker.com/build/building/multi-platform/)
- [GitHub Actions: docker/build-push-action](https://github.com/docker/build-push-action)
- [QEMU User Emulation](https://www.qemu.org/docs/master/user/index.html)
- [AWS Session Manager Plugin Installation](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html)

## Example Files

See the following files in this repository for complete examples:

- `.github/workflows/docker-multiarch.yml` - GitHub Actions workflow
- `Dockerfile.example` - Example multi-architecture Dockerfile with detailed comments

## Conclusion

Multi-architecture Docker builds require careful attention to architecture-specific dependencies. By using Docker's built-in `TARGETPLATFORM` argument and implementing proper conditional logic, you can create Docker images that work correctly across different CPU architectures.

The key takeaway: **Never hardcode architecture-specific URLs or package names in your Dockerfile when building for multiple platforms.**
