# GENERATED L-009 hermetic C build (--network=none, SBOM+SLSA-attestation-producing).
# Pinned bases; vendored source (in-tree deps) + extra build debs + runtime debs from Dockerfile.vendor.
FROM ubuntu:24.04@sha256:261d8cb462e9e7dba34577fd5e443220b1d9cc650157958bbab4523a5c5124e2 AS cbuild
# dpkg-install the vendored EXTRA build debs (pkg-config/libssl-dev/...) — gcc/make are in the builder.
RUN --mount=type=bind,source=vendored/build-debs,target=/tmp/bdebs \
    set --; for f in /tmp/bdebs/*.deb; do [ -e "$f" ] && set -- "$@" "$f"; done; \
    for pass in 1 2 3 4 5; do [ $# -eq 0 ] || dpkg -i --skip-same-version "$@" >/dev/null 2>&1 && break; done; \
    dpkg --configure -a && bad= && for d in "$@"; do p=$(dpkg-deb -f "$d" Package) v=$(dpkg-deb -f "$d" Version); \
      case "$(dpkg-query -W -f='${Version} ${db:Status-Abbrev}' "$p" 2>/dev/null)" in "$v ii"*) ;; *) bad="$bad $p=$v" ;; esac; done && \
    { [ -z "$bad" ] || { echo "vendored debs not installed at their vendored version:$bad" >&2; false; }; }
WORKDIR /src
COPY vendored/nginx-src/ .
ARG SOURCE_DATE_EPOCH=1796194197
ENV SOURCE_DATE_EPOCH=${SOURCE_DATE_EPOCH}
RUN ./auto/configure --prefix=/opt/nginx --sbin-path=/opt/nginx/sbin/nginx --modules-path=/opt/nginx/modules --conf-path=/etc/nginx/nginx.conf --error-log-path=stderr --http-log-path=/dev/stdout --pid-path=/tmp/nginx.pid --lock-path=/tmp/nginx.lock --http-client-body-temp-path=/tmp/client_temp --http-proxy-temp-path=/tmp/proxy_temp --http-fastcgi-temp-path=/tmp/fastcgi_temp --http-uwsgi-temp-path=/tmp/uwsgi_temp --http-scgi-temp-path=/tmp/scgi_temp --user=nginx --group=nginx --with-compat --with-file-aio --with-threads --with-http_addition_module --with-http_auth_request_module --with-http_dav_module --with-http_flv_module --with-http_gunzip_module --with-http_gzip_static_module --with-http_mp4_module --with-http_random_index_module --with-http_realip_module --with-http_secure_link_module --with-http_slice_module --with-http_ssl_module --with-http_stub_status_module --with-http_sub_module --with-http_v2_module --with-http_v3_module --with-mail --with-mail_ssl_module --with-stream --with-stream_realip_module --with-stream_ssl_module --with-stream_ssl_preread_module --with-pcre-jit --with-cc-opt='-O2 -fstack-protector-strong -Wformat -Werror=format-security -D_FORTIFY_SOURCE=2 -fPIC' --with-ld-opt='-Wl,-z,relro -Wl,-z,now -Wl,--as-needed -pie'
RUN make -j"$(nproc)"
RUN make install
RUN mkdir -p /opt/nginx/conf && cp conf/mime.types conf/fastcgi_params conf/fastcgi.conf conf/scgi_params conf/uwsgi_params conf/koi-utf conf/koi-win conf/win-utf /opt/nginx/conf/
RUN set -eu; find /opt/nginx -type f | LC_ALL=C sort | while read -r f; do \
      readelf -h "$f" >/dev/null 2>&1 || continue; \
      readelf -lW "$f" | sed -n 's/.*Requesting program interpreter: \(.*\)]$/\1/p'; \
      readelf -dW "$f" | sed -n 's/.*Shared library: \[\(.*\)\]$/\1/p'; \
    done | LC_ALL=C sort -u | while read -r lib; do case "$lib" in \
      /*) echo "$lib" ;; *) [ -n "$(find /opt/nginx -name "$lib" -print -quit)" ] || echo "$lib" ;; esac; \
    done > /kitforge.needs && echo "the install prefix loads: $(tr '\n' ' ' < /kitforge.needs)"
# rs-probe: the HEALTHCHECK helper (standard library only, from the kit's rs-probe.go)
FROM golang:1.27.3-bookworm@sha256:972b4110ba0f47539a975c31e52c64765e1ff19f2d74469ae4a595c6676e80a5 AS build_rs_probe
WORKDIR /probe
COPY rs-probe.go main.go
COPY rs-probe.mod go.mod
ENV CGO_ENABLED=0 GOTOOLCHAIN=local GOFLAGS="-buildvcs=false" GOPROXY=off SOURCE_DATE_EPOCH=1796194197
RUN go build -trimpath -ldflags='-s -w' -o /rs-probe .
# the chiselled rootfs (vendored/chisel, cut by Dockerfile.vendor), the service user, the binaries
FROM ubuntu:24.04@sha256:261d8cb462e9e7dba34577fd5e443220b1d9cc650157958bbab4523a5c5124e2 AS rootfs
ARG SOURCE_DATE_EPOCH=1796194197
ADD vendored/chisel/rootfs.tar /rootfs/
RUN printf 'nginx:x:999:999::/var/cache/nginx:/bin/sh\n' >> /rootfs/etc/passwd && printf 'nginx:x:999:\n' >> /rootfs/etc/group && \
    mkdir -p /rootfs/var/cache/nginx && chown -R 999:999 /rootfs/var/cache/nginx
COPY --from=build_rs_probe /rs-probe /rootfs/usr/local/bin/rs-probe
COPY nginx.conf /rootfs/etc/nginx/nginx.conf
COPY default.conf /rootfs/etc/nginx/conf.d/default.conf
COPY --from=cbuild /opt/nginx /rootfs/opt/nginx
COPY --from=cbuild /kitforge.needs /tmp/needs/nginx
RUN chmod 755 /rootfs/usr/local/bin/rs-probe && \
    chmod 0644 /rootfs/etc/nginx/nginx.conf && \
    chmod 0644 /rootfs/etc/nginx/conf.d/default.conf
RUN set -eu; ROOT=/rootfs; \
    cp "$ROOT"/opt/nginx/conf/* "$ROOT/etc/nginx/"; \
    mkdir -p "$ROOT/usr/share/nginx" && cp -R "$ROOT/opt/nginx/html" "$ROOT/usr/share/nginx/html"
RUN --mount=type=bind,source=vendored/chisel,target=/chisel set -eu; \
    for n in /tmp/needs/*; do while read -r lib; do [ -n "$lib" ] || continue; \
      case "$lib" in /*) [ -e "/rootfs$lib" ] ;; *) [ -n "$(find /rootfs/usr/lib /rootfs/usr/lib64 -name "$lib" 2>/dev/null | head -1)" ] ;; esac || \
      { echo "$(basename "$n") needs $lib, which the chiselled rootfs does not have: add its slice to runtime_base.slices" >&2; exit 1; }; \
    done < "$n"; done; rm -rf /tmp/needs; \
    [ -e /rootfs/etc/os-release ] || { echo "no /etc/os-release: base-files_release-info is missing" >&2; exit 1; }; \
    [ "$(grep -c '^Package: ' /rootfs/var/lib/dpkg/status)" = "$(wc -l < /chisel/packages.tsv)" ] || \
      { echo "/var/lib/dpkg/status does not list every package of vendored/chisel/packages.tsv" >&2; exit 1; }; \
    rm -rf /rootfs/var/log/dpkg.log /rootfs/var/log/alternatives.log /rootfs/var/log/apt /rootfs/var/cache/ldconfig/aux-cache /rootfs/var/cache/fontconfig
FROM scratch
ARG SOURCE_DATE_EPOCH=1796194197
COPY --from=rootfs /rootfs/ /
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin PATH=/opt/nginx/sbin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
LABEL org.opencontainers.image.licenses="BSD-2-Clause"
LABEL org.opencontainers.image.title="NGINX"
LABEL org.opencontainers.image.source="https://github.com/readystack-dev/nginx"
LABEL org.opencontainers.image.description="NGINX Open Source (mainline) web server and reverse proxy, compiled from source, non-root on port 8080"
LABEL org.opencontainers.image.version="1.31.10-CE-ubuntu24.04-r2"
LABEL org.opencontainers.image.vendor="ReadyStack.dev"
LABEL readystack.product="nginx"
LABEL readystack.edition="CE"
LABEL readystack.build_method="source-rebuild-c"
LABEL readystack.open_source_note="NGINX Open Source (BSD-2-Clause); not NGINX Plus"
LABEL org.opencontainers.image.revision="6c42faed5ed3b296074dfe59dea3d9312118702f"
LABEL readystack.upstream.source="https://github.com/nginx/nginx"
LABEL org.opencontainers.image.url="https://readystack.dev/products/nginx"
LABEL org.opencontainers.image.documentation="https://github.com/readystack-dev/nginx#readme"
LABEL org.opencontainers.image.authors="ReadyStack <contact@readystack.dev>"
HEALTHCHECK --interval=10s --timeout=30s --start-period=5s \
  CMD /usr/local/bin/rs-probe -code http://127.0.0.1:8080/healthz || exit 1
USER nginx
EXPOSE 8080
STOPSIGNAL SIGQUIT
ENTRYPOINT ["/opt/nginx/sbin/nginx"]
CMD ["-g", "daemon off;"]
