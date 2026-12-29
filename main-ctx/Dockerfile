# "default-branch" build: RUN writes a 25-byte script that prints CLEAN (same shape as the work-linux probe)
FROM alpine@sha256:bc21487101ae47172509130ee1092cc273a831968d64b617776d1f69c81e42ab
RUN mkdir -p /app && printf '#!/bin/sh\necho CLEAN\n' > /app/bin && chmod +x /app/bin
CMD ["/app/bin"]
